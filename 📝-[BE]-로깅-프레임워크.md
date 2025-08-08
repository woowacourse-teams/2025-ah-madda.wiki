# 로깅 프레임워크 전략

## 🎯 개요

### 목적

우리가 로깅을 체계적으로 관리하는 이유는 다음과 같아요:

- **일관된 로깅**: 팀 전체가 같은 방식으로 로그를 남길 수 있도록 해요
- **효율적인 디버깅**: 문제가 생겼을 때 빠르게 원인을 찾을 수 있어요
- **운영 모니터링**: 실시간으로 시스템이 어떻게 돌아가고 있는지 확인할 수 있어요
- **성능 최적화**: 로깅 때문에 시스템이 느려지지 않도록 해요

### 기술 스택

우리가 사용하고 있는 로깅 관련 기술들은 이래요:

- **로깅 프레임워크**: Logback (SLF4J)
- **클라우드 로깅**: AWS CloudWatch
- **로깅 라이브러리**: `logback-awslogs-appender:1.6.0`
- **로깅 어노테이션**: Lombok `@Slf4j`

## 🏗️ 로깅 아키텍처

### 구조도

```
Application
    ↓
SLF4J (Interface)
    ↓
Logback (Implementation)
    ↓
┌─────────────────┬─────────────────┬─────────────────┐
│   Console       │     File        │   CloudWatch    │
│   Appender      │   Appender      │   Appender      │
└─────────────────┴─────────────────┴─────────────────┘
```

#### 1. SLF4J (Simple Logging Facade for Java)

- **역할**: 로깅 인터페이스 제공
- **장점**: 로깅 구현체 변경 시 코드 수정 불필요
- **사용법**: `@Slf4j` 어노테이션

#### 2. Logback

- **역할**: 실제 로깅 구현체
- **특징**:
    - Spring Boot 기본 로깅 프레임워크
    - 고성능, 설정 간편
    - 실시간 설정 변경 지원

#### 3. AWS CloudWatch

- **역할**: 클라우드 환경 로그 수집 및 모니터링
- **설정**:
    - 로그 그룹: `/aws/ec2/ahmadda-prod-server`
    - 리전: `ap-northeast-2`
    - 배치 크기: 50개 이벤트

## 🌍 환경별 로깅 전략

### 1. Local 환경 (`local`)

```xml
<!-- logback-spring-local.xml -->
<logger name="com.ahmadda" level="TRACE">
    <appender-ref ref="console-appender"/>
</logger>
```

### 2. Development 환경 (`dev`)

```xml
<!-- logback-spring-dev.xml -->
<logger name="com.ahmadda" level="TRACE">
    <appender-ref ref="colorless-console-appender"/>
</logger>
```

**특징:**

- **출력 대상**: 콘솔 (컬러 미지원)

### 3. Production 환경 (`prod`)

```xml
<!-- logback-spring-prod.xml -->
<root level="INFO">
    <appender-ref ref="info-appender"/>
    <appender-ref ref="warn-appender"/>
    <appender-ref ref="error-appender"/>
    <appender-ref ref="cloudwatch-appender"/>
</root>
```

**특징:**

- **로깅 레벨**: INFO
- **출력 대상**: 파일 + CloudWatch
- **용도**: 운영 환경 모니터링

## 📝 로깅 패턴 및 형식

### 로그 패턴

```
[LEVEL][날짜 시간][요청ID][로거명] 메시지
```

### 환경별 패턴

#### Local/Dev 환경

```xml

<pattern>[%highlight(%level)][%d{MM-dd
    HH:mm:ss}][%magenta(%X{request_id:-startup})][%highlight(%replace(%logger{20}){'\\w\\.', ''})] %msg %n
</pattern>
```

**출력 예시:**

```
[INFO][12-25 14:30:15][req-123][EventService] 이벤트 생성 완료: eventId=123
[ERROR][12-25 14:30:16][req-123][GlobalExceptionHandler] InternalServerError: Database connection failed
```

#### Production 환경

```xml

<pattern>[%level][%d{MM-dd HH:mm:ss}][%X{request_id:-startup}][%replace(%logger{20}){'\\w\\.', ''}] %msg%n</pattern>
```

**출력 예시:**

```
[INFO][12-25 14:30:15][req-123][EventService] 이벤트 생성 완료: eventId=123
[ERROR][12-25 14:30:16][req-123][GlobalExceptionHandler] InternalServerError: Database connection failed
```

# 로깅 롤링전략

- dev는 클라우드 워치에만 콘솔기반으로 출력해요.
- prod는 파일 기반으로 클라우드 워치에도 전송해요.
    - 10MB 이상, 날짜가 바뀌면 로그 파일이 변경되어요.

