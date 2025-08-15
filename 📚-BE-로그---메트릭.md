# 📜 로깅 관련 기술

우리가 사용하고 있는 로깅 관련 기술들은 이래요.

- **로깅 프레임워크**: Logback (SLF4J)
- **클라우드 로깅**: AWS CloudWatch


### ❓ 왜 이렇게 했나요?

Logback 말고도 Logback의 성능적인 한계를 개선한 `log4j2` 같은 라이브러리가 있어요.  
하지만 저희는 아직 성능을 최적화해야 할 단계가 아니고, **서비스를 얼마나 안정적으로 운영할 수 있는지**가 더 중요하다고 생각했어요.  
그래서 익숙하게 사용해왔고 레퍼런스가 많은 Logback을 선택해 본질적인 운영 안정성에 집중하기로 했고,  
추후 성능 문제가 실제로 발생한다면 `log4j2` 도입을 검토할 예정이에요.

또한, 저희 팀원들 대부분 과거에 **ELK 스택**이나 **Loki + Grafana**를 이용해 로그 시스템을 직접 구축한 경험이 있어요.  
하지만 실제로 운영해보니 현재 프로젝트 규모와 상황에서는 너무 무겁고 과한 선택이라고 느꼈어요.  
AWS CloudWatch만으로도 충분히 모니터링이 가능하고, 비용 부담도 크지 않을 것으로 판단해  
이번 프로젝트에서는 CloudWatch를 사용하기로 했어요. 


## 로깅 아키텍처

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

## 환경별 로깅 전략

### Local 환경

```xml
<!-- logback-spring-local.xml -->
<root level="INFO">
    <appender-ref ref="console-appender"/>
</root>
```

- 출력 대상: 컬러 콘솔
- 목적: 개발자가 로컬에서 디버깅 시 바로 보기 좋게

### Dev 환경

```xml
<!-- logback-spring-dev.xml -->
<root level="INFO">
    <appender-ref ref="console-colorless-appender"/>
</root>
```

- 출력 대상: 콘솔(컬러 없음) + CloudWatch
- 목적: 서버 로그를 CloudWatch로 모아 원격 모니터링 가능

### ❓ 설정에는 CloudWatch 관련 설정이 보이지 않는데요?
네, dev 환경의 logback 설정에는 CloudWatch로 전송하는 설정이 없어요.  
dev 환경에서는 **docker 로그 드라이버**를 이용해 CloudWatch로 전송하고 있기 때문이에요.  
이 방식은 logback에 별도 설정을 추가하지 않아도 되고,  
배포 자동화 시 docker 이미지 태그와 동일하게 CloudWatch 로그 스트림을 지정할 수 있어서  
특정 배포 버전의 로그를 더 쉽게 추적하고 버그를 빠르게 찾을 수 있어요.

### Prod 환경

```xml
<!-- logback-spring-prod.xml -->
<root level="INFO">
    <appender-ref ref="file-info-appender"/>
    <appender-ref ref="file-warn-appender"/>
    <appender-ref ref="file-error-appender"/>
    <appender-ref ref="cloudwatch-info-appender"/>
    <appender-ref ref="cloudwatch-warn-appender"/>
    <appender-ref ref="cloudwatch-error-appender"/>
</root>
```

- 출력 대상: 파일 + CloudWatch
- 목적: 안정성과 추적성 강화

### ❓ 여기에는 CloudWatch 관련 설정이 있네요?
네, prod 환경에서는 logback을 이용해 CloudWatch로 전송하고 있어요.  
docker 로그 드라이버를 이용해 전송하려면 콘솔 출력이 필요한데,  
prod 환경에서는 콘솔 로그가 필요하지 않아요.  
또한, 추후 WAS 인스턴스가 여러 대로 늘어났을 때 docker 방식으로 처리하면  
로그 관리가 더 복잡해질 수 있다고 판단해,  
prod 환경에서는 logback을 이용해 CloudWatch로 직접 전송하도록 했어요.

### ❓ 파일에도 저장하시네요?
네, prod 환경에서 CloudWatch 전송만 믿고 가는 건 위험하다고 판단했어요.  
만약 전송 과정에서 오류가 발생하면 로그를 전혀 확인하지 못하기 때문이에요.  
그래서 file에도 함께 저장하고 있고,  
저장은 컨테이너 볼륨을 통해 EC2 내부 디스크에 남기고 있어요.

### ❓ 레벨별로 따로 관리하시네요?
네, prod 환경에서는 로그 레벨별로 파일과 CloudWatch를 각각 분리해 관리하고 있어요.  
이렇게 하면 원하는 레벨의 로그만 빠르게 확인할 수 있어,  
운영 중 발생한 문제를 신속하게 파악하는 데 유리해요. 
실제로 데모데이 때, 예외 로그가 한곳에 몰려 있어서  
어떤 예외로 문제가 발생했는지 찾는 데 시간이 오래 걸린 경험이 있었어요.  
그 이후로는 레벨별로 구분해 저장하도록 개선했습니다.

# 📝 로그 레벨

애플리케이션의 상태와 흐름을 더 잘 파악하기 위해  
우리는 로그 레벨을 구분해서 사용하고 있어요.  
각 레벨은 중요도와 목적에 따라 다르게 활용돼요.

## Error(에러)  
아주 중대한 문제가 발생한 것으로, 반드시 기록해야 합니다.  
보통 자바 애플리케이션에서 처리되지 않은 예외(unhandled exception)는 에러로 기록됩니다.

## Warn(경고)  
잠재적으로 에러가 될 수 있으나, 애플리케이션이 처리한 이벤트입니다.  
예를 들어, 타사 시스템과의 데이터 연동이 처음에는 실패했지만  
두 번째 시도에서 성공했다면, 경고로 기록합니다.

## Info(정보)
‘상시(Common)’ 로그 메시지입니다.  
대부분의 상황에서 애플리케이션이 어떻게 작동하고 있는지를 이해하는 데 유용한,  
주요 실행 이벤트를 나타냅니다.

## Debug(디버그)
Info 메시지만으로는 부족할 때, 매우 세분화된(fine-grained) 정보를 남깁니다.

### Reference  
Troubleshooting JAVA: 자바 잘 읽는 법  
라우렌 치우 스필커 지음

### ❓ 로그를 남길 때, 무엇을 고민하나요?

저희는 로그를 그저 남기기보다   
"무엇을 기록할지, 왜 기록하는지"를 항상 함께 고민하고 있어요.

아직 경험이 많지 않아 부족할 수도 있지만,  
그만큼 더 깊이 생각하고, 더 나은 방향을 찾기 위해 노력하고 있어요.

# 📊 메트릭 관련 기술

우리가 사용하고 있는 메트릭 관련 기술들은 이래요.

- **메트릭 수집**: Micrometer (Spring Actuator)
- **클라우드 모니터링**: AWS CloudWatch

### ❓ 왜 이렇게 했나요?
Micrometer를 사용하기 위해 **Spring Actuator** 의존성을 추가했어요.  
사실 메트릭 정보를 수집 및 전송하는 데에는 Micrometer만으로도 충분하지만,  
Spring에서는 Micrometer 사용을 Actuator 기반으로 구성해두었기 때문에  
Actuator를 함께 사용하는 것이 훨씬 자연스럽고 편리해요. 
덕분에 다양한 메트릭을 손쉽게 설정하고 관리할 수 있어요.

또한, 앞서 로깅에서 설명한 것처럼  
저희 팀원 대부분이 과거에 Prometheus, Grafana 등  
여러 메트릭 모니터링 기술을 도입해본 경험이 있어요.  
근데 실제로 운영해보니, 지금 프로젝트 규모와 상황에서는 좀 무겁고 과한 선택이더라고요.  

그래서 이번에는 **CloudWatch만으로도 충분**하다고 판단했고,  
비용 부담도 크지 않다고 판단해서 최종적으로 CloudWatch를 선택했어요.

## 환경별 메트릭 전략

### Local 환경

```yaml
management:
  metrics:
    enable:
      all: false
```

### ❓ 왜 이렇게 했나요?
로컬 환경에서는 메트릭을 굳이 수집하거나 전송할 필요가 없다고 판단했어요.  
개발 단계에서는 로그만으로도 충분히 원인을 파악할 수 있고,  
불필요한 메트릭 수집은 오히려 노트북의 CPU·메모리 자원과 네트워크를 불필요하게 소모할 수 있기 때문이에요.

### Dev / Prod 환경

```yaml
management:
  metrics:
    enable:
      system.cpu.usage: true
      jvm.memory.used: true
      jvm.memory.max: true
      http.server.requests: true
      tomcat.threads: true
      app.health.status: true
      executor: true
      hikaricp.connections.active: true
      hikaricp.connections.pending: true
      hikaricp.connections.max: true
      hikaricp.connections.timeout: true
      logback.events: true
```

### ❓ 왜 이렇게 했나요?

개발 환경에서는 필요할 경우 다양한 부하를 걸어보며 실험할 수 있고,  
운영 환경에서는 메트릭 정보를 수집해 서비스 상태를 모니터링할 수 있어요.  

하지만 불필요한 메트릭까지 전부 수집하면 성능에 영향을 줄 수 있다고 판단해,  
각 메트릭을 하나씩 공부하면서 **필요하다고 판단되는 것만 선택적으로 활성화**하고 있어요.

만약 기존처럼 Grafana처럼 대시보드를 손쉽게 만들 수 있는 모니터링 도구를 사용했다면  
모든 메트릭을 전송했을 수도 있지만,  
이번에는 CloudWatch에서 대시보드를 직접 구성해보면서  
메트릭을 하나씩 열어가며 배우고 있어요.


<p align="right"><i>Version 4.3</i></p>