# 로깅 프레임워크

## 🎯 개요

### 기술 스택

우리가 사용하고 있는 로깅 관련 기술들은 이래요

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

## 🌍 환경별 로깅 전략

### 1. Local 환경

```xml
<!-- logback-spring-local.xml -->
<logger name="com.ahmadda" level="TRACE">
    <appender-ref ref="console-appender"/>
</logger>
```

### 2. Dev 환경

```xml
<!-- logback-spring-dev.xml -->
<logger name="com.ahmadda" level="TRACE">
    <appender-ref ref="colorless-console-appender"/>
</logger>
```

**특징:**

- **출력 대상**: 콘솔 (컬러 미지원) +  CloudWatch

### ❓ 설정에는 CloudWatch 관련 설정이 보이지 않는데요?
네, logback 설정에는 cloudWatch로 보내는 설정ㅇ ㅣ존재 하지 않아요.
docker 명령어를 이용해서 cloudWatch로 보내기 때문이에요. 
보다 간단하게 로그 모니터링 시스템을 구축할 수도 있고, 개발 서버 배포 자동화에서 docker 이미지의 태그와 동일하게 cloudWatch 로그 스트림을 지정하여 버그를 더 손 쉽게 찾기 위함이에요, 

### 3. Prod 환경 (`prod`)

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


### ❓ 여기에는 clodwatch 관련 설정이 있네요?
네 prod에서는 logback을 이용해서 cloudwatch로 전송하고 있어요. docker 명령어로 전송하기 위해서는 콘솔 입력이 필요한데 prod 환경에는 콘솔 로그가 필요하지 않아요. 그리고 추후 여러대의 was를 고려했을 때 docker와 같은 명령어로 처리하기에는 더 복잡해질 것이라고 판단하여 prod 에서는 logback을 이용해서  cloudwatch로 전송하고 있어요.


### ❓ 파일에도 저장하시네요?
네, 아무래도 prod 환경에서 cloudwatch로 전송되는 로그만 믿고 사용하기에는 위험핟가 ㅗ판단했어요. 만약 로그 전송에서 오류가 발생할 경우 로그를 전혀 찾지 못하기 떄문이에요. 때문에 flie에도 저장하고 있어요. 당연하게 컨테이너 볼륨을 이용해서 ec2 내부에 저장하고 있고요. 

