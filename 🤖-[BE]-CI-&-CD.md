# CI
**Continuous Integration**
- 개발자가 작업한 코드를 자주(=하루에 여러 번) 메인 브랜치에 통합하고, 자동으로 빌드 및 테스트를 수행하는 개발 문화 및 기술적 프로세스

## 무엇을 하려고하나요?
- 특정 브랜치에 올라온 코드가 테스트를 통과하여 오는 것을 기대하였어요.
- 테스트 결과를 쉽게 PR 본문에서 보는 것을 기대하였어요.

## 어떻게 해결했나요?
- 특정 브랜치에 push시 테스트 실행 및 결과를 PR 코멘트에 포함하도록 CI 워크플로우를 설정 하였어요.
- 자세한 CI 플로우 다이어그램은 다음과 같습니다.

<img width="1228" height="512" alt="image" src="https://github.com/user-attachments/assets/a0bceba6-badd-4d67-bcb1-4b20953e9fe3" />

# CD
**Continuous Delivery**

CD에는 Delivery,Deployment로 나뉩니다.
저희는 현재 Delivery방식의 CD를 채택하고있어요. 

용어 | 정의 | 배포 여부 | 테스트 통과 후
-- | -- | -- | --
Continuous Delivery (지속적 인도) | 자동으로 빌드 + 테스트 + (스테이징/개발 서버 등까지) 배포됨 | ✅ 자동 배포됨 (운영 제외) | 운영 배포는 수동
Continuous Deployment (지속적 배포) | 자동으로 운영까지 배포됨 | ✅ 운영까지 자동 배포됨 | 운영 반영도 자동


## 무엇을 하려고하나요?
- 특정 브랜치에 병합된 코드가 서버에 자동으로 배포 되기를 기대하였습니다.
- 코드 서빙은 Docker를 채택하였습니다. [Docker 채택 이유](https://github.com/woowacourse-teams/2025-ah-madda/wiki/%E2%9A%99%EF%B8%8F-BE-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)

## 어떻게 해결했나요?
- 특정 브랜치에 병합된 경우 Docker를 이용해 빌드하여 Dockerhub에 저장합니다.
- self hosted runner에게 배포를 요청하여 Dockerhub에서 poll 및 배포합니다. [self hosted runner](https://github.com/woowacourse-teams/2025-ah-madda/discussions/133)
  
- 자세한 CD 플로우 다이어그램은 다음과 같습니다.

<img width="1538" height="547" alt="image" src="https://github.com/user-attachments/assets/53446ebe-7145-4909-b2e8-428acd6bf20d" />

<p align="right"><i>Version 1.0</i></p>

