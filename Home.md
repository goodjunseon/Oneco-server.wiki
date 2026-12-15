## 원코 서버 개발 문서

원코는 부모와 자녀가 함께 미션을 정하고, 자녀가 퀴즈를 풀며 경제와 금융을 배우는 서비스입니다.

## 아키텍처

**[원코의 헥사고날 아키텍처와 도메인별 책임 분리](https://github.com/goodjunseon/Oneco-server/wiki/원코의-헥사고날-아키텍처와-도메인별-책임-분리)**

같은 학습 기록인데, 왜 저장할 때는 포트를 사용하고 조회할 때는 어댑터를 직접 호출했을까요?

원코가 도메인별로 패키지를 나누고 포트와 어댑터를 둔 이유를 `dev`의 카테고리 조회 코드로 살펴봅니다. 이어서 `refactor/1`에서 퀴즈 재시도와 미션 승인 규칙을 어디에 두었는지, 가족과 학습 기록 사이의 순환 의존성을 어떻게 끊고 검증했는지 이야기합니다.

[기존 구조도](https://github.com/goodjunseon/Oneco-server/blob/176876196c06582492c92d225ac484bc5436f0e9/docs/imgs/oneco-software-arch.png) · [설계 검토 이슈 #1](https://github.com/goodjunseon/Oneco-server/issues/1) · [리팩터링 PR #2](https://github.com/goodjunseon/Oneco-server/pull/2)
