<html><head></head><body><h1>CI</h1>
<p>선택지: 도입, 도입 안 함<br>
선택: <code>도입</code></p>
<h3>❓ 왜 이렇게 하나요?</h3>
<p>저희는 안정적인 코드 통합과 빠른 피드백을 위해 CI를 도입했어요.</p>
<p>특정 브랜치에 올라온 코드가 테스트를 통과하는 것을 보장하고,<br>
테스트 결과를 PR에서 바로 확인할 수 있게 만들고 싶었어요.</p>
<p>그래서 특정 브랜치에 push할 때마다 자동으로 테스트가 실행되고,<br>
그 결과가 PR 코멘트에 표시되도록 CI 워크플로우를 설정했어요.</p>
<p>개발자가 작업한 코드를 자주 메인 브랜치에 통합하면서도<br>
자동 빌드와 테스트로 코드 품질을 유지할 수 있죠.</p>
<p>자세한 CI 플로우 다이어그램은 다음과 같아요.</p>
<p><img src="https://github.com/user-attachments/assets/a0bceba6-badd-4d67-bcb1-4b20953e9fe3" alt="CI 플로우 다이어그램"></p>
<h1>CD</h1>
<p>선택지: Continuous Delivery, Continuous Deployment<br>
선택: <code>Continuous Delivery</code></p>
<h3>❓ 왜 이렇게 하나요?</h3>
<p>CD에는 두 가지 방식이 있어요.</p>

용어 | 정의 | 배포 여부 | 테스트 통과 후
-- | -- | -- | --
Continuous Delivery (지속적 인도) | 자동으로 빌드 + 테스트 + (스테이징/개발 서버 등까지) 배포됨 | ✅ 자동 배포됨 (운영 제외) | 운영 배포는 수동
Continuous Deployment (지속적 배포) | 자동으로 운영까지 배포됨 | ✅ 운영까지 자동 배포됨 | 운영 반영도 자동


<p>저희는 Continuous Delivery 방식을 선택했어요.<br>
운영 환경까지 완전 자동화하기보다는<br>
마지막 배포 단계에서 한 번 더 확인하는 게 안전하다고 판단했거든요.</p>
<p>특정 브랜치에 병합된 코드가 서버에 자동으로 배포되도록 하고,<br>
코드 서빙은 Docker를 채택했어요. <a href="https://github.com/woowacourse-teams/2025-ah-madda/wiki/%E2%9A%99%EF%B8%8F-BE-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D">Docker 채택 이유</a></p>
<p>그래서 특정 브랜치에 병합되면 Docker로 빌드해서 Dockerhub에 저장하고,<br>
self hosted runner가 Dockerhub에서 이미지를 가져와 배포하도록 설정했어요. <a href="https://github.com/woowacourse-teams/2025-ah-madda/discussions/133">self hosted runner</a></p>
<p>자세한 CD 플로우 다이어그램은 다음과 같아요.</p>
<p><img src="https://github.com/user-attachments/assets/53446ebe-7145-4909-b2e8-428acd6bf20d" alt="CD 플로우 다이어그램"></p>

<p align="right"><i>Version 1.0</i></p>