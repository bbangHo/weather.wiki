## 문제 상황 - 대량 요청 시 **커넥션 타임아웃 발생**

- 성능 테스트 중 **커넥션 수와 동일한 수준의 동시 요청**을 보냈을 때,
- 일부 요청에서 **커넥션 타임아웃** 문제가 지속적으로 발생
- 초기에는 AOP 내의 Repository 접근 + `OSIV(false)` 설정이 원인이라고 추측했으나, 해당 설정 변경 이후에도 문제가 지속됨

## 근본 원인 분석

- 오랜 분석 끝에, **기본 키 매핑 전략**이 `GenerationType.AUTO`로 설정되어 있었음을 발견
- Hibernate 5.0 이후, MySQL에서 `AUTO`는 내부적으로 `TABLE` 전략을 사용하게 됨

> TABLE 전략은 별도의 시퀀스 테이블(hibernate_sequence)을 이용하여 ID를 생성
> 
> 
> → 이때, ID 생성 시 **추가 커넥션**이 발생
> 
> → 커넥션 풀이 가득 찬 상태에서 또 하나의 커넥션을 대기 → **데드락 및 타임아웃 발생
> [MySQL + JPA 데드락 이슈](https://github.com/bbangHo/weather/wiki/MySQL----JPA-%EB%8D%B0%EB%93%9C%EB%9D%BD-%EC%9D%B4%EC%8A%88)** 
> 

## 데드락 해결 방안 - 기본 키 매핑 전경

- 모든 엔티티의 기본 키 매핑 전략을 `GenerationType.IDENTITY`로 일괄 변경
- IDENTITY는 DB의 **AUTO_INCREMENT**를 사용해 추가 커넥션 없이 기본 키를 생성
- 해당 수정 이후 **데드락 및 커넥션 타임아웃 문제가 완전히 해소**

```java
// 변경 전
@Id
@GeneratedValue(strategy = GenerationType.AUTO)

// 변경 후
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
```

## 단건 쿼리 해결 방안 - 벌크 쿼리 도입

- 해당 과정에서 `saveAll()`이 내부적으로 `save()`를 사용하기 때문에 단건 쿼리가 발생함을 인지하였습니다.
- 이를 해결하기 위해 JdbcTemplate 를 사용하여 벌크 쿼리를 날리는 방식으로 해결합니다.

### 기존 방식 - JPA saveAll을 사용한 개별 삽입 방식

```java
@Async("WeatherCUDExecutor")
@Transactional
public void saveWeathersAsync(Long locationId, List<Weather> newForecast) {
    Location location = locationRepository.safeFindById(locationId);

    List<Weather> weatherList = new ArrayList<>(newForecast).stream()
            .peek(weather -> weather.addLocation(location))
            .toList();

    // 내부적으로 save() 사용 -> 시퀀스 테이블 조회를 위해 커넥션 획득 -> 데드락
    weatherRepository.saveAll(weatherList); 
}
```

- **기본 키 전략 AUTO(Table 전략)** 사용 시 `select for update`가 추가되어 데드락 발생

### JdbcTemplate 기반 벌크 삽입

```java
@Async("WeatherCUDExecutor")
@Transactional
public void bulkSaveWeathersAsync(Long locationId, List<Weather> newForecast) {
    Location location = locationRepository.safeFindById(locationId);
    weatherRepository.batchSave(newForecast, location);
}

public void batchSave(List<Weather> newForecast, Location location) {
    String query = "INSERT INTO weather(basetime, location_id, wind_speed, ....) VALUES (?, ?, ?,....)";
    batchUpdateWeathers(query, newForecast, location);
}
```

- JPA 대신 `JdbcTemplate`을 활용해 `batchUpdate`로 처리
- 커넥션 수 최소화 + 트랜잭션 부하 감소 → **데드락 방지 및 성능 향상**

### JdbcTemplate 기반 벌크 업데이트

```java
public void batchUpdate(List<Weather> weatherList, Location location) {
    String query =
        "INSERT INTO weather(basetime, ....) "
                + "VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?) "
                + "ON DUPLICATE KEY UPDATE "
                + "basetime = VALUES(basetime), wind_speed = VALUES(wind_speed), ....";
    batchUpdateWeathers(query, weatherList, location);
    em.clear();
}
```

- `ON DUPLICATE KEY UPDATE` 를 통해 새로운 데이터 insert와 기존 데이터 update를 한 쿼리에 수행

## 결과 요약

![image](https://github.com/user-attachments/assets/15b04673-bcb1-4c44-95e2-ac6d4c9af772)

- **벌크 저장은 기존 대비** `약 55% 성능 향상(142.9ms → 63.7ms)`
**벌크 갱신은 튀는 경우를 제외하면 속도는 비슷한 모습이다.**
- **트랜잭션 수 감소, 커넥션 점유 시간 단축, 전체 요청 처리 효율 증가**라는 구조적 개선을 달성

### 한계

- JdbcTemplate를 사용하여 배치를 구현했기 때문에 쿼리가 스트링으로 작성되어 typesafe하지 못함. 컬럼명이 변경된다면 컴파일 단계에서 잡을 수 없다.
    - EntityQL을 도입할 수도 있겠지만 설정이 복잡하다. 테이블의 컬럼명이 변경될 일은 없을거라 판단하여 여기서 마무리한다.
    - https://jojoldu.tistory.com/558

### 로그

[벌크_쿼리_도입_전후_로그.zip](https://github.com/user-attachments/files/20907552/_._._._.zip)


```java
벌크 쿼리 도입 전후 로그
ㄴ저장_갱신 로그 벌크 쿼리 O.txt
ㄴ저장_갱신 로그 벌크 쿼리 X.txt
```

## 참고

https://vladmihalcea.com/why-you-should-never-use-the-table-identifier-generator-with-jpa-and-hibernate/