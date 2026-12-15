## 원코 서버 개발 문서

원코는 부모와 자녀가 함께 미션을 정하고, 자녀가 퀴즈를 풀며 경제와 금융을 배우는 서비스다.

## 아키텍처

**[원코의 헥사고날 아키텍처와 도메인별 책임 분리](https://github.com/goodjunseon/Oneco-server/wiki/원코의-헥사고날-아키텍처와-도메인별-책임-분리)**

`dev`의 카테고리 조회로 포트와 어댑터의 역할을 살펴본다. 이어서 `refactor/1`에서 퀴즈 재시도와 미션 승인 규칙을 어디로 옮겼는지, 패키지 순환을 어떻게 끊고 검증했는지 정리했다.

[기존 구조도](https://github.com/goodjunseon/Oneco-server/blob/176876196c06582492c92d225ac484bc5436f0e9/docs/imgs/oneco-software-arch.png) · [설계 검토 이슈 #1](https://github.com/goodjunseon/Oneco-server/issues/1) · [리팩터링 PR #2](https://github.com/goodjunseon/Oneco-server/pull/2)
