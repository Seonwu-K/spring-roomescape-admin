# spring-roomescape-admin

우아한테크코스 8기 레벨2 방탈출 예약 관리 미션 저장소입니다.

| 미션 | PR | 코드 |
| --- | --- | --- |
| 방탈출 예약 관리 (1~4단계) | [#437](https://github.com/woowacourse/spring-roomescape-admin/pull/437) | [seonwu-k](https://github.com/Seonwu-K/spring-roomescape-admin/tree/seonwu-k) |

- 미션에서 학습한 내용: [학습 정리](https://github.com/Seonwu-K/woowacourse-mission-log/blob/main/missions/L2-roomescape-admin.md)

## 미션 개요

방탈출 카페 관리자가 전화나 현장에서 받은 예약을 직접 등록하고 관리하는 API를 만든다. 화면은 만들지 않는다.

이 미션은 스프링 웹 애플리케이션 기술 학습과 함께, 내 학습 방법을 다듬는 메타 학습을 같이 진행한다. 단계마다 부딪히는 어려움의 종류가 다르므로(MVC 개념 → DB 연동 문법 → 도메인 간 의존 → 계층 분리 판단) 단계가 바뀔 때마다 학습 전략을 다시 정해 본다.

## 기능 요구사항

### 1단계 - 웹 요청과 응답

- 예약 조회(`GET /reservations`), 추가(`POST /reservations`), 삭제(`DELETE /reservations/{id}`) API를 만든다.
- DB 없이 메모리(`List`, `AtomicLong`)에 예약을 저장한다.

### 2단계 - 데이터베이스 연동

- 서버를 재시작해도 예약이 남도록 H2와 `JdbcTemplate`으로 저장소를 바꾼다.
- 메모리 저장 코드를 지우고, 예약을 추가하면 DB가 만든 id를 응답에 담는다.

### 3단계 - 시간 관리

- 관리자가 예약 시간을 매번 직접 입력하지 않도록 시간 추가·조회·삭제 API(`/times`)를 만든다.
- 예약의 `time` 컬럼을 시간 테이블을 참조하는 `time_id`로 바꾸고, 예약 조회 응답에 시간 정보를 객체로 담는다.

### 4단계 - 계층 분리

- 컨트롤러에 몰려 있던 웹 처리, 비즈니스 흐름, DB 접근을 Controller, Service, DAO(Repository), Domain으로 나눈다.
- 나눈 클래스를 스프링 빈으로 등록하고, 컨트롤러에는 `JdbcTemplate`이 남지 않아야 한다.
- 선택: 같은 기능을 콘솔 UI에서도 쓸 수 있게 만들어 계층 분리가 다른 UI에서 재사용되는지 확인한다.

## 프로그래밍 요구사항

- Java Style Guide를 따른다.
- 2~3단계에서는 레벨1에서 배운 JUnit 단위 테스트만 쓴다. 주어진 RestAssured 테스트 외에 Spring Boot Test, Mock 같은 새 테스트 기법은 들이지 않는다.

## 과제 진행 요구사항

- `docs/study-log/`에 학습 로그를 3회 이상 남긴다. 로그마다 막힌 것의 종류, 시도한 학습 전략, 전략 평가, AI 피드백, 다음에 바꿀 것을 적는다.
- `docs/study-log/README.md`에 학습법 v1 → v2 → v3 변천과 코칭에서 받은 아이디어, 적용 결과를 정리한다.
