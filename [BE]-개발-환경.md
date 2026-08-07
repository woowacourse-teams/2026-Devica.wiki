# 개발 환경 구축 결과

팀원 전원이 동일한 기준으로 제품을 개발·빌드·테스트·실행할 수 있는 환경을 구축했다.
이 문서는 그 구성과 실행 방법, 선택의 근거, 검토한 대안, 실제 확인 결과를 담는다.

---

## 1. 개발 환경 구성 및 실행 방법

### 1-1. 기술 스택

| 항목 | 결정 | 버전                  |
|---|---|---------------------|
| 언어 | Java | 21 (LTS)            |
| 프레임워크 | Spring Boot | 4.1.0               |
| 빌드 도구 | Gradle | 9.5.1 (Wrapper로 고정) |
| 패키징 | jar (내장 Tomcat) | —                   |
| DB 접근 | Spring Data JPA (Hibernate) | Boot 관리 버전          |
| 템플릿 엔진 | Thymeleaf | Boot 관리 버전          |
| DB | MySQL | 8.4 (LTS)           |
| 실행 환경 | Docker / Docker Compose | —                   |
| 테스트 | JUnit 5 + AssertJ | Boot 관리 버전          |
| 테스트 DB | 운영과 동일 | 8.4 (LTS)           |
| 코드 스타일 | intellij-java-wooteco-style + `.editorconfig` | —                   |

의존성 버전은 Spring Boot BOM이 관리한다. 검증된 조합이 깨질 수 있으므로 개별 버전을 임의로 명시하지 않는다.

<br>

### 1-2. 로컬 실행 구조

```
┌─────────────────────────────┐
│  개발자 로컬                  │
│                             │
│  IntelliJ ──► Spring Boot   │   ← 앱은 IDE에서 직접 실행
│                 │           │
│                 ▼           │
│  ┌──────────────────────┐   │
│  │ Docker               │   │
│  │  mysql      :3306    │◄──┘   ← 개발용 DB
│  │  mysql-test :3307    │◄──────← 테스트용 DB
│  └──────────────────────┘   │
└─────────────────────────────┘
```

**로컬에서 앱은 컨테이너에 넣지 않는다.** 브레이크포인트와 즉시 재실행이 개발 속도를 좌우하므로 앱은 IDE에서 띄우고, 팀원 간 차이가 실제로 문제를 일으키는 DB만 컨테이너로 통일한다. 배포 시에는 앱과 DB를 각각 컨테이너로 분리해 실행한다(배포 문서에서 다룬다).

| | 로컬 실행 | 로컬 테스트 |
|---|---|---|
| 실행 주체 | IntelliJ ▶ | `./gradlew test` |
| 붙는 DB | `devica-mysql` :3306 | `devica-mysql-test` :3307 |
| 읽는 설정 | `application.yml` + `application-local.yml` | `src/test/resources/application.yml` |
| 활성 프로파일 | `local` (`profiles.default`) | 없음 (`default`) |
| `ddl-auto` | `update` | `create-drop` |
| 데이터 보존 | 볼륨 `mysql-data`, 재시작해도 유지 | 볼륨 없음 |

`docker compose up -d` 한 번이면 두 DB가 함께 뜨므로, 앱을 켜둔 채 테스트를 돌려도 서로의 데이터를 건드리지 않는다.

테스트는 별도 프로파일을 쓰지 않는다. `src/test/resources/application.yml`이 클래스패스 우선순위에 따라 main의 `application.yml`을 **대체**하므로(병합이 아니다), 테스트는 자동으로 3307 포트를 바라본다. 대신 main에 적은 값 중 테스트에도 필요한 것은 이 파일에 다시 적어야 한다.

<br>

### 1-3. 사전 준비물

| 항목 | 확인 명령 |
|---|---|
| JDK 21 (Eclipse Temurin 권장) | `java -version` |
| Docker Desktop | `docker compose version` |
| Git | `git --version` |
| IntelliJ IDEA (Community/Ultimate 무관) | — |


<br>

### 1-4. 최초 세팅

**1) 저장소 클론 후 IntelliJ로 열기**

```bash
git clone <저장소 URL>
cd devica
```

`File > Open` → 클론한 폴더 선택 → "Load Gradle Project".

**2) IntelliJ 설정**

| 위치 | 설정 | 값 |
|---|---|---|
| Build Tools > Gradle | Gradle JVM | 21 |
| Editor > File Encodings | Global / Project / Properties | 모두 UTF-8 |
| Editor > Code Style > Java | Import Scheme | `intellij-java-wooteco-style.xml` |
| Tools > Actions on Save | Reformat code, Optimize imports | 체크 |

앞의 두 개는 필수다. 인코딩이 MS949로 잡혀 있으면 한글이 컴파일 시점에 깨진다.

**3) DB 컨테이너 실행**

```bash
docker compose up -d
docker compose ps
```

두 컨테이너 모두 `(healthy)`가 될 때까지 기다린다. 최초 실행 시 `health: starting` 상태에서 앱을 띄우면 연결에 실패한다.

**4) 애플리케이션 실행**

IntelliJ에서 `DevicaApplication`을 실행한다. 아래 로그가 보이면 성공이다.

```
No active profile set, falling back to 1 default profile: "local"
Tomcat started on port 8080 (http)
Started DevicaApplication in x.xxx seconds
```

컨트롤러가 없는 동안 http://localhost:8080 은 404가 정상이다.

**5) 테스트 실행**

```bash
./gradlew test          # Windows: .\gradlew.bat test
```

`BUILD SUCCESSFUL`이 나오면 세팅 완료다.

<br>

### 1-5. 자주 쓰이는 명령어

| 하려는 일 | 명령 |
|---|---|
| DB 컨테이너 켜기 / 끄기 | `docker compose up -d` / `docker compose down` |
| 컨테이너 상태 확인 | `docker compose ps` |
| DB 접속 | `docker compose exec mysql mysql -uroot -proot devica` |
| 개발 DB 초기화 | `docker compose down -v && docker compose up -d` |
| 전체 테스트 | `./gradlew test` |
| PR 전 검증 (컴파일 + 테스트) | `./gradlew build` |

Gradle 명령은 항상 로컬 설치본이 아니라 Wrapper(`./gradlew`, Windows는 `.\gradlew.bat`)로 실행한다. 버전이 고정되어야 빌드 결과가 팀원 간에 같아진다.

<br>

### 1-6. 공통 환경 설정 

| 파일 | 역할 |
|---|---|
| `docker-compose.yml` | DB 버전·계정·포트·문자셋을 코드로 고정 |
| `gradle/wrapper/` | Gradle 버전 고정 (개인 설치 불필요) |
| `build.gradle`의 toolchain | 각자의 `JAVA_HOME`과 무관하게 JDK 21로 컴파일 |
| `.editorconfig` | 스타일 XML을 임포트하지 않아도 들여쓰기·인코딩·줄바꿈은 자동 통일 |
| `.gitattributes` | 줄바꿈을 LF로 정규화해 Windows/Mac 혼용 시 전체 파일 변경 오탐 방지 |


포트가 충돌하는 팀원은 설정 파일을 고치는 대신 환경변수로 덮어쓴다(`DB_PORT`, `TEST_DB_PORT`). 설정 파일을 직접 수정하면 그 변경이 PR에 섞여 다른 팀원의 환경을 깨뜨린다.

---

## 2. 주요 기술 선택 — 판단 근거와 검토한 대안

### 언어·프레임워크 — Java + Spring Boot

팀원 전원이 이미 익숙해 학습 비용이 없고, AOP·Validation·트랜잭션 등 Spring 생태계의 기능을 그대로 쓸 수 있다.

**검토한 대안 — Node.js + Express**

백엔드와 프론트엔드를 같은 언어로 개발할 수 있다는 장점이 있다. 그러나 팀 전원이 Java + Spring Boot에 익숙하므로 학습 비용이 더 크다. 언어 분리로 생기는 컨텍스트 전환 비용은 서버와 프론트엔드의 책임을 명확히 나누면 상당 부분 상쇄된다고 판단했다.

<br>

### Spring Boot 4.1.0

기능보다 **지원 기간**을 우선 기준으로 삼았다.

| 버전 | OSS 지원 종료 | 판단 |
|---|---|---|
| 3.5.x (마지막 3.x) | 2026-06-30 — 이미 종료 | 보안 패치 불가 |
| 4.0.x | 2026-12-31 | 프로젝트 기간 중 만료 |
| **4.1.x** | **2027-07-31** | 채택 |

3.x는 이미 오픈소스 지원이 끝나 보안 패치를 받을 수 없고, 4.0은 지원 기간이 5개월뿐이라 프로젝트 도중 다시 올려야 한다. 실질적으로 4.1이 유일한 선택지였다. 마이너 버전 내 패치는 버그·보안 수정만 담기므로 올릴 이유는 있어도 내릴 이유는 없다.

<br>

### JDK 21

Spring Boot 4.1은 Java 17~26을 지원한다. 그중 LTS이면서 라이브러리 호환성과 운영 사례가 충분히 축적된 21을 골랐다. 17보다 현대적인 기능(Virtual Threads 포함)을 쓸 수 있고, 25는 LTS지만 검증 사례가 21만큼 쌓이지 않았다.

<br>

### 빌드 도구 — Gradle 9.5.1

Wrapper로 버전을 고정할 수 있어 팀원이 Gradle을 따로 설치할 필요가 없다. 증분 빌드·빌드 캐시로 반복 빌드가 빠르고, 테스트·정적 분석·배포 자동화를 태스크로 확장하기 쉽다. Spring Boot 4.1이 요구하는 Gradle 8.14 이상을 충족하는 정식 릴리스 중 안정적으로 검증된 버전으로 9.5.1을 고정했다.

**검토한 대안 — Maven**

XML 설정이 정형화되어 읽기 쉽다는 장점이 있으나, 반복 빌드 효율과 자동화 확장성에서 Gradle이 유리하다.

<br>

### DBMS — MySQL 8.4

리뷰 공유 서비스는 사용자·전자기기·카테고리·리뷰·태그처럼 관계가 명확한 정형 데이터를 다룬다. 스키마와 제약조건으로 무결성을 관리해야 하고, 조회·필터링·정렬·페이지네이션에는 관계형 모델과 인덱스로 충분하다. 팀원 모두 MySQL 사용 경험이 있어 연동과 장애 대응이 빠르다. 버전은 LTS 중에서 안정화가 더 진행된 8.4를 택했다.

**검토한 대안 — PostgreSQL / NoSQL**

PostgreSQL은 JSONB와 고급 SQL로 복잡한 데이터 처리에 강하지만, 현재 서비스에서 그 기능이 필요한 지점이 명확하지 않다. 팀에 익숙한 사람이 없어 학습 비용이 제품 개발 시간을 잠식한다. 다루는 데이터가 관계 중심의 정형 데이터라 NoSQL도 맞지 않는다.

**트레이드오프:** 나중에 복잡한 데이터 처리가 필요해지면 MySQL의 표현력이 제약이 될 수 있다.

<br>

### DB 접근 기술 — Spring Data JPA

도메인 로직 중심의 객체지향 설계를 지향하므로 JDBC보다 ORM이 적절하다고 판단했다.

**검토한 대안 — QueryDSL**

동적 쿼리를 타입 안전하게 작성할 수 있지만, 요구사항이 확정되지 않은 시점에 세팅 비용을 먼저 치를 이유가 없다. 복잡한 동적 쿼리의 필요성이 실제로 드러나면 추가한다.

<br>

### 로컬 실행 방식 — Docker Compose로 DB 구성

팀원의 OS가 서로 다르므로 DB를 로컬에 직접 설치하면 버전·설정·포트가 제각각이 된다. 컨테이너로 고정하면 이 차이가 사라진다. 개발 DB와 테스트 DB를 별도 컨테이너로 분리해, 개발 중 데이터와 테스트 데이터가 섞이지 않게 했다.

**검토한 대안 — 앱까지 컨테이너 / MySQL 로컬 설치**

- **앱까지 컨테이너로 실행** — 운영과 환경이 완전히 같아지지만, 코드 한 줄 고칠 때마다 이미지를 다시 빌드해야 해 개발 속도가 크게 떨어지고 디버거 연결도 번거롭다. 운영 환경 재현은 배포 단계에서 하고 로컬은 개발 속도를 우선했다.
- **MySQL 로컬 설치** — 컨테이너 기동 시간이 없어 빠르지만, 팀원마다 버전·설정·포트가 달라지는 문제가 그대로 남는다. 이 프로젝트가 피하려는 것 자체다.

**트레이드오프:** 로컬 실행 방식과 운영 실행 방식이 달라 "로컬은 되는데 배포하면 안 되는" 문제가 생길 여지가 있다. 이 간극은 배포 단계에서 별도로 다룬다.

<br>

### JUnit 5 + AssertJ

둘 다 Spring Boot test starter에 기본 포함되어 추가 의존성이 필요 없다. 테스트 코드는 명세서 역할도 하므로 가독성이 중요한데, AssertJ의 메서드 체이닝이 이를 높여준다.

<br>

### 테스트 DB — MySQL 8.4 (운영과 동일 버전, 별도 컨테이너로 격리)

테스트의 목적은 **운영에서 실제로 동작할지**를 검증하는 것이다. DBMS가 다르면 그 검증은 성립하지 않는다. H2와 MySQL은 SQL 문법, 제약조건, 트랜잭션 동작이 다르기 때문에, 이 차이에서 오는 환경별 오류를 줄이기 위해 MySQL을 사용한다.

이 MySQL 환경은 Docker 컨테이너로 구성한다. 컨테이너로 구성하면 팀원 모두가 동일한 MySQL 환경에서 테스트할 수 있다. 또한 테스트가 실제 프로덕션에 영향을 줄 수 없도록, prod와는 별개의 테스트 전용 컨테이너를 사용해 환경을 완전히 격리한다.

**검토한 대안 — H2 / Testcontainers**

| 대안 | 장점 | 포기한 이유 |
|---|---|---|
| H2 (인메모리) | 컨테이너 불필요, 매우 빠름 | MySQL과 SQL 문법·타입·제약 동작이 다르다. MySQL 전용 함수나 `ON DUPLICATE KEY UPDATE`를 쓰는 순간 검증이 불가능해진다. 통과하지만 믿을 수 없는 테스트는 없느니만 못하다 |
| Testcontainers | 운영과 동일한 이미지, 테스트 간 격리 확실, CI 설정 부담 적음 | 실행에 회당 8~15초. 기술적으로는 현재 선택보다 낫지만, 팀원들이 아직 Docker에 익숙하지 않아 학습 비용이 이미 충분히 발생한 상태다. 여기에 Testcontainers까지 도입하는 것은 무리라고 판단해, 팀이 아직 겪지 않은 문제를 미리 해결하는 도구로 보고 보류했다 |

**트레이드오프 — 감수하기로 한 것**
1. `@Transactional`로 롤백되지 않는 통합 테스트에서는 데이터가 남아 테스트 간 격리가 보장되지 않는다.
2. CI를 붙일 때 `docker-compose.yml`과 별개로 CI용 테스트 DB를 정의해야 한다.
3. 컨테이너를 켜지 않으면 테스트가 `Communications link failure`로 실패한다.

위 문제가 실제로 반복되면 Testcontainers로 전환한다. "안 쓴다"가 아니라 "문제를 먼저 겪고 나서 도입한다"는 뜻이다.

<br>

### 스키마 관리 — `ddl-auto`

초기에는 도메인이 자주 바뀌므로 엔티티 변경이 테이블에 바로 반영되는 쪽이 빠르다. local은 `update`, test는 `create-drop`으로 둔다. 운영에서는 `update`를 쓰지 않고 `validate` 또는 `none`으로 둔다.

**검토한 대안 — Flyway**

SQL 파일로 스키마 변경 이력을 관리해 누가 언제 무엇을 바꿨는지 추적되고 운영에서 안전하다. 다만 테이블을 바꿀 때마다 SQL을 손으로 써야 해서, 도메인이 하루에도 몇 번씩 바뀌는 초기 단계에는 속도를 크게 떨어뜨린다.

**트레이드오프:** `update`는 컬럼 추가만 반영하고 삭제·타입 변경은 반영하지 않는다. 필드 이름을 바꾸면 옛 컬럼이 그대로 남는다. 로컬 DB가 이상하면 `docker compose down -v`로 초기화한다. **실제 사용자 데이터가 쌓이기 시작하면 Flyway를 도입한다.**

<br>

### 코드 스타일 — intellij-java-wooteco-style + `.editorconfig`

팀 규모가 작고 빠른 검증이 목표라 컨벤션을 자체 설계할 여력이 없다. 검증된 공개 스타일 중 팀 전원이 이미 써본 wooteco 스타일은 도입 비용이 사실상 없다. `.editorconfig`를 함께 두어 스타일 XML을 임포트하지 않은 팀원도 최소한의 일관성은 자동으로 확보되게 했다.

**검토한 대안 — Google / Naver / Palantir 스타일, Checkstyle**

공개된 다른 스타일도 검증되어 있으나, 팀이 이미 써본 wooteco 스타일이 합의 비용 없이 바로 적용된다. Checkstyle은 규칙 위반 시 빌드를 실패시켜 강제할 수 있지만, 규칙 세트를 고르고 합의하는 비용이 먼저 들고 초반에는 "로직은 멀쩡한데 스타일 때문에 PR이 막히는" 상황을 겪는다.

**트레이드오프:** 스타일에 강제력이 없다. 팀원이 설정하지 않으면 막을 방법이 없고, 리뷰에서 지적하는 것으로 대신한다. 스타일 지적이 반복되기 시작하면 그때가 Checkstyle 도입 시점이다.

---

## 3. 환경 재현 및 실행 확인 결과

### 검증 환경

| 항목 | 값                        |
|---|--------------------------|
| OS | Windows 11/ macOS        |
| 검증 일자 | 2026-08-06               |
| JDK | 21.0.2                   |
| Docker | 28.1.1 / Compose v2.35.1 |

<br>

### 확인 결과

| # | 항목 | 결과 |
|---|---|---|
| 1 | JDK 21 확인 (`java -version`) | 통과 — 21.0.2 |
| 2 | Docker Compose 확인 (`docker compose version`) | 통과 — v2.35.1 |
| 3 | `docker compose up -d` 후 두 컨테이너 `(healthy)` | 통과 — `devica-mysql` 3306, `devica-mysql-test` 3307 모두 healthy |
| 4 | `./gradlew test` | **BUILD SUCCESSFUL** (20초, Gradle 9.5.1) |
| 5 | 애플리케이션 실행 | 통과 — 프로파일 `local`, Tomcat 8080, `Started DevicaApplication in 4.609 seconds` |
| 6 | 개발 DB 연결 | 통과 — `jdbc:mysql://localhost:3306/devica`, MySQL 8.4.11 연결 확인 |
| 7 | http://localhost:8080 응답 | 404 (컨트롤러 미구현 상태의 정상 응답) |

엔티티(`@Entity`) 클래스가 아직 없으므로 테이블은 생성되지 않는다. `SHOW TABLES;`가 비어 있는 것이 현 시점의 정상 상태다.

<br>

### 팀원 재현 기록

팀원 3명이 **각자의 환경에서 문서를 따라** 위 절차를 재현했다. 전원 막힌 지점 없이 완료했다.

| 팀원    | OS | 실행 일자 | 막힌 지점 | 
|-------|---|---|---|
| 라텔    | Windows 11 | 2026-08-06 | 없음 |
| 밤밤    | macOS | 2026-08-06 | 없음 |
| 와이제리  | macOS | 2026-08-06 | 없음 |

Windows와 macOS 양쪽에서 재현되었으므로, 팀이 쓰는 두 OS 모두에서 환경 구축과 제품 실행이 검증되었다.

> 이후 새 팀원이 막히는 지점은 문서의 결함으로 본다. 알려주는 대신 문서를 고친다.
