# MySQL + JPA 데드락 이슈

## 상황

- 요청이 조금 늘어나면 날씨 데이터 조회 API에서 커넥션 타임아웃이 발생하였음.
    - o.h.engine.jdbc.spi.SqlExceptionHelper : hikari-pool-1 – Connection is not available, request timed out after 30000ms.

## 문제가 발생한 API

![Mermaid_Chart_-_Create_complex_visual_diagrams_with_text _A_smarter_way_of_creating_diagrams -2025-06-14-034140](https://github.com/user-attachments/assets/8e5dc369-8453-4e34-8335-9edefe0290c0)

조금 복잡하지만 설명하자면

1. 날씨 데이터 GET 요청
    
    > 왜 GET 요청에서 삽입과 갱신 로직이 존재하나요?
    → 구현 당시에 외부 API 일일 호출 건수 제한이 있어서 어쩔 수 없었음
    > 
2.  날씨 데이터 존재 유무 확인
    1. 데이터 존재
        1. 갱신 여부 확인 및 비동기 갱신 메서드 호출
        2. DB에 값 요청 및 응답
    2. 데이터 없음
        1. 외부 API에 데이터 요청
        2. 비동기 저장 로직 호출 후 응답

## 처음에는…

위 로직 중 어느 한 군데에서 추가 커넥션을 요구하여 데드락이 발생하는 줄 알았습니다

그래서 `Converter`에서의 지연로딩, AOP에서의 커넥션 획득 요청 등을 의심했습니다만.. 그런 요청은 없었고 N+1 떄문이가 싶어 엔티티간 연관관계를 확인했습니다만 이것도 원인이 아니었습니다. 

## 원인은

비동기 저장 로직인 `WeatherService.saveWeatherAsync()` 의 로직 안에서 `WeatherRepository.saveAll()` 에서 문제가 발생했습니다. 

결론적으로 **하나의 트랜잭션에서 동시에 2개의 커넥션을 요청**한 것이었습니다. 

```java
public class Weather extends BaseEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    @Column(name = "weather_id")
    private Long id;
    
    ...
```

```java
@Async("WeatherCUDExecutor")
@Transactional
public void saveWeathersAsync(Long locationId, List<Weather> newForecast) {
    ...
    weatherRepository.saveAll(newForecast);
}
```

## jpa에서 키 생성 전략을 AUTO로 설정하면..

> https://github.com/brettwooldridge/HikariCP/issues/442#issuecomment-146096704
> 

> 이것은 Hibernate 5.0 이후의 기본 전략입니다. 이전 버전의 경우, 이 전략은 [hibernate.id](http://hibernate.id/) .new_generator_mappings 구성 속성을 통해 활성화됩니다. 이 전략을 사용할 때 AUTO는 항상 SequenceStyleGenerator로 해결됩니다. 기본 데이터베이스가 시퀀스를 지원하는 경우, SEQUENT 생성기가 사용됩니다. 그렇지 않으면, 대신 `TABLE 생성기`가 사용됩니다

This is the default strategy since Hibernate 5.0. For older versions, this strategy is enabled through the [`hibernate.id.new_generator_mappings`](https://docs.jboss.org/hibernate/orm/5.2/userguide/html_single/Hibernate_User_Guide.html#configurations-mapping) configuration property . When using this strategy, `AUTO` always resolves to `SequenceStyleGenerator`. If the underlying database supports sequences, then a SEQUENCE generator is used. Otherwise, a TABLE generator is going to be used instead

 https://docs.jboss.org/hibernate/orm/5.2/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators-auto
> 

그렇습니다. `GenerationType.AUTO`로 설정하면 키 생성 전략이 Table로 동작합니다. 이게 왜 문제인가? 

> ID 채번을 위한 Query를 실행하는 과정에서 `Connection connection = jdbcConnectionAccess().obtainConnection();`코드가 실행 되며 2번째 Connection을 가지고 오게 됩니다. 

- https://techblog.woowahan.com/2663/
> 

정리하자면, Table 전략의 경우 엔티티 영속화 시점에 다음 Id를 모르기 때문에 DB에서 Select for Update 쿼리가 날라가는데 이 과정에서  추가적으로 커넥션을 하나 더 얻습니다. 그리고 해당 로직이 종료될 때까지 락(Lock) 합니다. 

하지만 부하 상황에서(커넥션이 고갈된 상황)는 추가 커넥션을 획득할 수 없기 때문에 데드락이 발생합니다.

1. api 요청 (풀에 커넥션 1개 남은 상황)
2. 트랜잭션 시작(풀에 커넥션 0개 남음)
3. ID를 얻어오기 위한 커넥션 획득 시도
    1. 부하 상황에서는 다른 요청에서도 3을 시도중일테니 무한 대기
4. 타임아웃 발생

이었떤겁니다

결과적으로 **키 생성 전략을 Identity로 변경하여 해결**하였습니다.

## @GeneratedValue(strategy = GenerationType.AUTO)로 설정한 이유?

- 이런 이슈가 있는지도 키 생성 전략이 AUTO로 설정되어있었는지도 몰랐습니다. 트랜잭션 당 1개의 커넥션만 사용할 거라 생각했어서.. 원인 파악도 오래걸렸던 이슈였습니다.

## 참고

> https://techblog.woowahan.com/2664/
> 
> 
> https://techblog.woowahan.com/2663/
> https://docs.jboss.org/hibernate/orm/5.2/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators-auto
> 
> https://www.inflearn.com/community/questions/89005/%EC%8B%A4%EB%AC%B4%EC%97%90%EC%84%9C-%EC%93%B0%EB%8A%94-%EA%B8%B0%EB%B3%B8%ED%82%A4%EC%99%80-%EA%B8%B0%EB%B3%B8%ED%82%A4%EC%9D%98-%EB%8F%8C%EC%95%84%EA%B0%80%EB%8A%94-%EA%B2%83%EC%9D%B4-%EA%B6%81%EA%B8%88%ED%95%A9%EB%8B%88%EB%8B%A4


> 
> https://velog.io/@sdsd0908/Batch-Insert-JPA-IDENTITY-%EA%B8%B0%EB%B3%B8%ED%82%A4-%EC%83%9D%EC%84%B1-%ED%95%9C%EA%B3%84-%EA%B7%B9%EB%B3%B5-%EC%8B%9C%EB%8F%84-MySQL
> 
> https://vladmihalcea.com/why-you-should-never-use-the-table-identifier-generator-with-jpa-and-hibernate/
>