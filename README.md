# 🎓 Tunit - 레슨 매칭·관리 플랫폼

> 학생과 튜터를 연결하고 레슨 계약·예약·일지를 관리하는 서비스의 백엔드 서버

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.4-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://adoptium.net/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue.svg)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED.svg)](https://www.docker.com/)

## 📋 목차

- [프로젝트 소개](#-프로젝트-소개)
- [주요 기능](#-주요-기능)
- [기술 스택](#-기술-스택)
- [아키텍처](#-아키텍처)
- [도메인 설계](#-도메인-설계)
- [주요 구현 사항](#-주요-구현-사항)
- [프로젝트 구조](#-프로젝트-구조)
- [실행 방법](#-실행-방법)
- [배포](#-배포)

---

## 🎯 프로젝트 소개

**Tunit**은 학생과 튜터를 연결하고 레슨 일정을 관리하는 플랫폼의 백엔드 서버입니다.
기존 예약 관리 플랫폼과 달리 1:N뿐 아니라 1:1 매칭을 지원하며,
정기 레슨(같은 요일·시간 자동 등록), 선착순 레슨, 상담/체험 레슨을 모두 다룹니다.

### 💡 프로젝트 목표

- **효율적인 매칭**: 지역·카테고리·정렬 조건으로 튜터를 검색하고 계약까지 연결
- **편리한 일정 관리**: 정규/선착순/체험 레슨 예약, 일정 변경·취소, 시간 겹침 방지
- **레슨 기록**: 레슨 일지와 학생 질문·튜터 답변으로 수업 이력 관리
- **실시간 소통**: Firebase FCM 푸시 알림

---

## ✨ 주요 기능

### 1️⃣ 사용자 관리
- 소셜 로그인 (Naver, Kakao OAuth2) — `provider + providerId` 조합으로 사용자 식별
- 학생/튜터/관리자 역할 (`STUDENT`, `TUTOR`, `ADMIN`)
- 세션 기반 인증, `@LoginUser`로 컨트롤러에서 세션 사용자 주입

### 2️⃣ 튜터
- 튜터 프로필 등록·수정 (사용자당 1개, `user_no` 유니크 제약)
- 레슨 카테고리/세부 카테고리, 활동 지역 설정
- 레슨 가능 시간 및 휴일(예외 일정) 관리
- 경력 이력(`TutorCareerHistory`) 관리
- 튜터별 FAQ 등록·정렬
- 튜터 검색 (조건 + 정렬)

### 3️⃣ 계약
- 계약 유형: **정규**(`REGULAR`), **선착순**(`FIRSTCOME`), **상담/체험**(`TRIAL`)
- 계약 상태: `REQUESTED → APPROVED → ACTIVE → END` (취소 `CANCELLED`, 중도종료 `TERMINATED`)
- **체험 레슨 흐름**: 학생이 후보 시간 최대 3개 제출 → 튜터가 하나를 확정하거나, 거절하면서 대안 시간 제안 → 학생이 제안 수락
- 금액 설정, 결제 상태 변경, 입금 계좌 안내 알림
- Excel 업로드로 기존 계약·레슨 일괄 등록

### 4️⃣ 레슨 예약
- 예약·일정 변경·취소, 튜터 직접 생성/삭제, 상태 변경
- 예약 상태: `REQUESTED`(대기) / `ACTIVE`(확정) / `COMPLETED` / `CANCELED` / `EXPIRED`(자동 만료)
- DB 제약(`EXCLUDE USING GIST`)으로 같은 튜터의 활성 예약끼리 시간 겹침 차단
- **비회원 예약**: 로그인 없이 체험 레슨 신청 → JWT 매직 링크로 예약 조회·승인/거절
- 레슨 요약 조회 (미확정 체험 계약은 1순위 후보 시간을 잠정 표시)

### 5️⃣ 레슨 일지
- 튜터가 레슨별 진도·피드백 작성/수정
- 학생 질문 → 튜터 답변
- 계약 단위로 일지 미작성 레슨 조회

### 6️⃣ 리뷰
- 레슨 리뷰 작성·수정·삭제, 튜터별/내 리뷰 조회
- 튜터 리뷰 통계(`TutorReviewStatistics`) 관리

### 7️⃣ 알림
- Firebase Cloud Messaging 푸시, 멀티 디바이스 토큰 관리
- 알림 목록·읽음 처리·삭제, 미읽음 개수 조회
- `@SendNotification` AOP + 도메인 이벤트 기반 알림, 트랜잭션 커밋 이후 발송

### 8️⃣ 배치
- Spring Batch + `@Scheduled`
  - `expireLessonsJob`: 매 30분 — 시간이 지난 대기(`REQUESTED`) 예약을 `EXPIRED` 처리
  - `completeLessonsJob`: 매시 10분 — 종료된 확정 예약을 `COMPLETED` 처리
- `/api/batch` 로 수동 실행 가능

---

## 🛠 기술 스택

| 구분 | 기술 |
|------|------|
| Framework | Spring Boot 3.5.4, Java 17, Gradle |
| Data | Spring Data JPA (Hibernate), PostgreSQL, H2 (runtime) |
| Security | Spring Security, OAuth2 Client, 세션 인증, JJWT 0.12 (비회원 매직 링크) |
| 기타 Spring | Spring Batch, Spring AOP, Validation, `@Async` |
| 외부 연동 | Firebase Admin SDK 9.2 (FCM) |
| 파일 처리 | Apache POI 5.2.3 (Excel) |
| 배포 | Docker (multi-stage), docker compose, Render |
| 테스트 | JUnit 5, Spring Boot Test, Spring Security Test, Spring Batch Test |
| 보조 도구 | Lombok, Prisma (`prisma/schema.prisma`, DB 스키마 참고용) |

---

## 🏗 아키텍처

### 계층형 아키텍처

```
┌─────────────────────────────────────────┐
│         Presentation Layer              │
│  (Controller, Handler, ArgumentResolver)│
├─────────────────────────────────────────┤
│          Application Layer              │
│      (Service, Event, Aspect)           │
├─────────────────────────────────────────┤
│           Domain Layer                  │
│    (Entity, Repository, DTO, Define)    │
├─────────────────────────────────────────┤
│       Infrastructure Layer              │
│  (Config, Security, Batch, Common)      │
└─────────────────────────────────────────┘
```

### 주요 설계 패턴
- **도메인 중심 패키지 구조**: `domain/{도메인}/{controller,service,repository,entity,dto,define,exception}`
- **이벤트 기반 처리**: `ApplicationEvent` + `@TransactionalEventListener(AFTER_COMMIT)` 로 도메인 간 결합도 감소
- **AOP**: `@SendNotification` 으로 비즈니스 로직과 알림 로직 분리
- **DB 제약으로 불변식 보장**: 예약 시간 겹침, 튜터 프로필 중복을 애플리케이션 검증 + DB 제약 이중으로 방어

---

## 📦 도메인 설계

| 도메인 | 주요 엔티티 | 역할 |
|--------|------------|------|
| `user` | `UserMain` | OAuth2 로그인, 사용자 역할·상태 |
| `tutor` | `TutorProfile`, `TutorAvailableTime`, `TutorAvailException`, `TutorCareerHistory`, `TutorLessons`, `TutorRegion` | 튜터 프로필·가능 시간·휴일·경력·카테고리·지역 |
| `student` | `StudentLessons`, `StudentRegions` | 학생 프로필, 관심 레슨·지역, 내 레슨 조회 |
| `contract` | `StudentTutorContract`, `ContractSchedule`, `ContractCancel`, `TrialContractCandidate`, `TrialContractProposal` | 계약·결제·체험 레슨 후보/제안, Excel 업로드 |
| `lesson` | `LessonReservation`, `LessonLog` | 레슨 예약·변경·취소, 비회원 예약, 레슨 일지 |
| `review` | `LessonReview`, `TutorReviewStatistics` | 리뷰, 튜터 리뷰 통계 |
| `faq` | `TutorFaq` | 튜터별 FAQ |
| `notification` | `NotifyPush`, `UserDeviceToken` | FCM 푸시, 디바이스 토큰, 이벤트/AOP 알림 |
| `region` | — | 시/도·시/군/구 데이터 제공 |

### 알림 이벤트
- `LessonConfirmedEvent`, `LessonCancelledEvent`, `ContractSignedEvent`, `PaymentCompletedEvent`, `ReviewRequestEvent`
- 알림 타입(`NotificationType`): `LESSON_REMINDER`, `LESSON_CONFIRMED`, `LESSON_CANCELLED`, `REVIEW_REQUEST`, `CONTRACT_SIGNED`, `CONTRACT_EXPIRED`, `PAYMENT_COMPLETED`, `PAYMENT_ACCOUNT_INFO`, `SYSTEM_NOTICE` 등

---

## 🌐 API 개요

| Prefix | 설명 |
|--------|------|
| `/api/users` | 내 정보, 로그아웃, 인증 상태 |
| `/api/students` | 학생 프로필 가입, 내 레슨 |
| `/api/tutor/profile` | 튜터 프로필 가입·조회·수정 |
| `/api/tutors` | 튜터 검색·상세, 튜터 FAQ (`/{tutorProfileNo}/faqs`, `/me/faqs`) |
| `/api/tutor/schedule` | 레슨 가능 시간, 휴일 |
| `/api/tutor/career-history` | 튜터 경력 |
| `/api/contracts` | 계약 CRUD, 상태 변경, 체험 레슨(`/trial`, `/{no}/trial/confirm·reject·accept-proposal`) |
| `/api/contracts/pay` | 결제 상태 변경 |
| `/api/contract/excel` | 계약 Excel 업로드 |
| `/api/lessons` | 레슨 조회·예약·변경·취소, 카테고리 |
| `/api/public/reservations` | 비회원 예약 생성, 매직 링크 조회·처리 |
| `/api/lesson-logs` | 레슨 일지, 질문·답변 |
| `/api/reviews` | 리뷰 |
| `/api/notifications` | 디바이스 토큰, 알림 목록·읽음·삭제·발송 |
| `/api/regions` | 지역 정보 |
| `/api/batch` | 배치 수동 실행 |

---

## 💎 주요 구현 사항

### 1. OAuth2 소셜 로그인
- `CustomOAuth2UserService` 에서 제공자별 응답을 정규화하고 `provider + providerId` 로 사용자 조회
- 성공/실패 핸들러에서 프론트(`service-url.web`)로 리다이렉트
- redirect-uri는 프론트 도메인 기준 (`${service-url.web}/login/oauth2/code/{provider}`)

### 2. 이벤트 + AOP 기반 알림
```java
@SendNotification(
    userNoSpEL = "#result.studentId",
    title = "계약 체결 완료",
    body = "튜터와의 계약이 성공적으로 체결되었습니다."
)
public ContractResponseDto createContract(ContractRequestDto dto) { ... }
```
- `SendNotificationAspect` 가 SpEL로 수신자를 구하고, 트랜잭션이 커밋된 뒤에만 푸시 발송
- 이벤트 리스너는 `@Async` + `@TransactionalEventListener(phase = AFTER_COMMIT)`

### 3. 레슨 시간 겹침 방지
`src/main/resources/db/migration/no_overlap_lesson_reservation.sql` 로 PostgreSQL 배제 제약을 추가합니다 (최초 1회 수동 실행).
```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
ALTER TABLE lesson_reservation
    ADD CONSTRAINT no_overlap_lesson_reservation
    EXCLUDE USING GIST (tutor_profile_no WITH =, date WITH =, tsrange(...) WITH &&)
    WHERE (status IN ('REQUESTED', 'ACTIVE', 'COMPLETED'));
```

#### Kafka → DB 제약으로 전환한 이유
초기에는 동시 예약 충돌을 막기 위해 레슨 예약 요청을 **Kafka**(로컬은 Redpanda)로 보내고, 단일 파티션·단일 컨슈머로 순서대로 처리했습니다.
이후 다음 이유로 Kafka를 제거하고 위 DB 제약으로 대체했습니다.

| | Kafka 방식 (이전) | DB 제약 방식 (현재) |
|---|---|---|
| 동시성 보장 | 단일 파티션·단일 컨슈머로 요청을 직렬화 (우회적) | PostgreSQL `EXCLUDE` 제약이 직접 차단 |
| 충돌 판정 범위 | 시작 시간 중심 | 시간 **범위** 겹침까지 차단 |
| 응답 방식 | fire-and-forget (요청 결과를 바로 알 수 없음) | 컨트롤러가 처리 후 즉시 성공/실패 응답 |
| 운영 부담 | 브로커 별도 운영 필요 | 추가 인프라 없음 (무료 호스팅 환경에 적합) |

변경 시 `spring-kafka` 의존성, `kafka` 패키지, Redpanda compose 서비스, Kafka 설정을 모두 제거했습니다.

### 4. 비회원 예약 (매직 링크)
- 로그인 없이 체험 레슨 예약 생성 (`ReservationSource.GUEST`)
- JWT로 서명한 토큰 링크로 예약 조회 및 승인/거절

### 5. 세션 사용자 주입
```java
@GetMapping("/me")
public ResponseEntity<?> me(@LoginUser SessionUser user) { ... }
```
`LoginUserArgumentResolver` 가 세션에서 사용자 정보를 꺼내 파라미터로 주입합니다.

### 6. Excel 일괄 등록
Apache POI 기반 `ExcelParser` / `ExcelLessonReservationParser` 로 계약·레슨을 업로드합니다. 자세한 형식은 [계약 Excel 업로드 가이드](./CONTRACT_EXCEL_UPLOAD_GUIDE.md) 참고.

---

## 📂 프로젝트 구조

```
tunit/
├── src/main/java/com/tunit/
│   ├── TunitApplication.java
│   ├── domain/
│   │   ├── user/          # 사용자, OAuth2
│   │   ├── tutor/         # 튜터 프로필·일정·경력 (init/: 초기 데이터)
│   │   ├── student/       # 학생
│   │   ├── contract/      # 계약·결제·체험 레슨·Excel
│   │   ├── lesson/        # 예약·비회원 예약·카테고리 (feedback/: 레슨 일지)
│   │   ├── review/        # 리뷰·통계
│   │   ├── faq/           # 튜터 FAQ
│   │   ├── notification/  # 알림 (event/, aspect/, annotation/, scheduler/)
│   │   └── region/        # 지역
│   ├── common/
│   │   ├── config/        # SecurityConfig, FirebaseConfig, AsyncConfig, WebConfig
│   │   ├── handler/       # GlobalApiExceptionHandler, OAuth2 성공/실패 핸들러
│   │   ├── session/       # @LoginUser, SessionUser, ArgumentResolver
│   │   ├── util/          # Excel 파서, 마스킹, 페이징, 요일 유틸
│   │   └── dto/           # PageResponse
│   └── batch/
│       ├── config/        # BatchConfig
│       ├── job/           # LessonStatusBatchJob
│       ├── scheduler/     # LessonBatchScheduler
│       └── controller/    # BatchController (수동 실행)
├── src/main/resources/
│   ├── application.yml            # 공통 설정 (git 미추적, application.yml.example 참고)
│   ├── application-local.yml      # 로컬 프로필
│   ├── application-prod.yml       # 운영 프로필 (시크릿은 환경변수)
│   ├── certs/                     # 인증서
│   └── db/migration/              # 수동 실행 SQL
├── src/test/java/com/tunit/       # 단위/통합 테스트
├── prisma/schema.prisma           # DB 스키마 (참고용)
├── Dockerfile
├── docker-compose.yml
└── build.gradle
```

---

## 🚀 실행 방법

### Prerequisites
- Java 17
- PostgreSQL (로컬은 `docker compose --profile local up postgres` 로 실행 가능)
- Firebase 프로젝트 서비스 계정 키 (FCM 사용 시)
- OAuth2 클라이언트 ID/Secret (Naver, Kakao)

### 1. 저장소 클론
```bash
git clone https://github.com/duswn1208/Tunit-server.git
cd Tunit-server
```

### 2. 설정 파일
```bash
cp src/main/resources/application.yml.example src/main/resources/application.yml
```
- 기본 활성 프로필은 `local` 입니다 (`application-local.yml`).
- DB 접속 정보, OAuth2 클라이언트, Firebase 설정을 채웁니다.
- `service-url.web`(프론트, 기본 `http://localhost:5173`) / `service-url.server`(기본 `http://localhost:8080`)

### 3. 빌드 및 실행
```bash
./gradlew clean build
./gradlew bootRun
```

### 4. 테스트
```bash
./gradlew test
./gradlew test --tests "com.tunit.domain.notification.*"
```

### 5. DB 제약 적용 (최초 1회)
```bash
psql "$DB_URL" -f src/main/resources/db/migration/no_overlap_lesson_reservation.sql
```

---

## 🐳 배포

### Docker
```bash
# .env.docker 에 환경변수 작성 후
docker compose up --build app
```
- `Dockerfile` 은 multi-stage 빌드 (`eclipse-temurin:17-jdk` → `17-jre`), `bootJar` 실행
- 컨테이너는 `SPRING_PROFILES_ACTIVE=prod` 로 실행

### 운영(prod) 환경변수

| 변수 | 설명 |
|------|------|
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | PostgreSQL 접속 정보 |
| `SERVICE_URL_WEB`, `SERVICE_URL_SERVER` | 프론트/서버 URL (OAuth redirect, CORS origin) |
| `NAVER_CLIENT_ID/SECRET`, `KAKAO_CLIENT_ID/SECRET` | OAuth2 클라이언트 |
| `FIREBASE_CONFIG_BASE64` 또는 `FIREBASE_CONFIG_PATH` | Firebase 서비스 계정 (base64 문자열 또는 파일 경로, 예: Render Secret File) |
| `PORT` | 서버 포트 (기본 8080) |

---

## 🧪 테스트

```
ContractServiceIntegrationTest     ContractServiceAccountTest     TrialContractServiceTest
ContractExcelServiceTest           ContractExcelRowParserTest     ContractExcelSaveDtoTest
LessonServiceTest                  GuestReservationServiceTest
TutorProfileServiceTest            TutorProfileServiceAccountTest TutorProfileAccountTest
TutorAvailableTimeServiceTest      RegionInitServiceTest
NotificationServiceTest            NotificationEventServiceTest   NotificationEventListenerTest
PushNotificationServiceTest        DeviceTokenServiceTest         NotifyPushTest  UserDeviceTokenTest
```

---

## 📖 추가 문서

- [설치/설정 가이드](./SETUP_GUIDE.md)
- [OAuth2 설정 가이드](./OAUTH2_GUIDE.md)
- [FCM 설정 가이드](./FCM_SETUP_GUIDE.md)
- [알림 사용 가이드](./NOTIFICATION_USAGE_GUIDE.md)
- [알림 기능 요약](./NOTIFICATION_PROJECT_SUMMARY.md)
- [계약 Excel 업로드 가이드](./CONTRACT_EXCEL_UPLOAD_GUIDE.md)
- [SSL 오류 해결](./SSL_ERROR_GUIDE.md)

---

## 🔧 개선 계획

- [ ] API 문서 자동화 (Swagger/SpringDoc)
- [ ] 수업 리마인더·리뷰 요청 스케줄러 구현 (`NotificationScheduler` 현재 골격만 존재)
- [ ] DB 마이그레이션 도구 도입 (Flyway 등)
- [ ] CI/CD 파이프라인 (GitHub Actions)
- [ ] 캐싱 (Redis)
- [ ] 모니터링 (Actuator, Prometheus/Grafana)
- [x] Docker 컨테이너화
