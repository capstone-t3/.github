<div align="center">

# Capstone Team 3

웨어러블 센서와 사건 녹음을 바탕으로 보호자가 아동의 상황을 파악하고 대응에 참고할 수 있도록 돕는 서비스

[Frontend](https://github.com/capstone-t3/Frontend) · [Backend](https://github.com/capstone-t3/Backend) · [AI](https://github.com/capstone-t3/AI)

</div>

---

## 프로젝트 소개

워치에서 수집한 센서 데이터를 분석해 감지 조건을 충족한 구간을 사건으로 기록합니다. 사건 녹음이 업로드되면 환경음과 발화를 분석해 당시 상황을 정리합니다. 보호자는 사건 기록과 관련 자료를 바탕으로 생성된 대응 가이드를 확인할 수 있습니다.

## 핵심 기능

| 기능 | 설명 |
| --- | --- |
| 관찰 세션 | 워치에서 수집한 센서 데이터를 세션별로 기록합니다. |
| 사건 자동 감지 | 센서 데이터를 모델로 분석하고 감지 조건을 충족하면 사건과 녹음 요청을 등록합니다. |
| 사건 녹음 분석 | 환경음을 분류하고 발화를 전사해 사건 당시의 상황을 정리합니다. |
| 보호자 대응 가이드 | 사건 상황과 관련된 자료를 검색해 보호자가 참고할 대응 가이드를 제공합니다. |

## 저장소

| 저장소 | 주요 기술 | 역할 |
| --- | --- | --- |
| [Frontend](https://github.com/capstone-t3/Frontend) | Kotlin | 앱 화면 및 사용자 기능 |
| [Backend](https://github.com/capstone-t3/Backend) | Java, Spring Boot, MySQL, Redis | 관찰 세션·사건 API, 센서 데이터 수집, 분석 및 가이드 생성 연동 |
| [AI](https://github.com/capstone-t3/AI) | Python | 센서 데이터 분석 및 감지 모델 |

프로젝트 저장소는 비공개이며, 접근 권한이 있는 계정에서 열 수 있습니다.

## 서버 검증

- 센서 데이터 전송부터 모델 감지와 사건 자동 생성까지 서버에서 확인했습니다.
- 사건 녹음 업로드 후 오디오 분석, 상황 분석, 보호자 가이드 생성까지 확인했습니다.

## 팀
## 👥 Team

| AI | BE | FE |
| :---: | :---: | :---: |
| <img src="https://github.com/jamsadang.png?size=96" width="80" alt="jamsadang"> | <img src="https://github.com/kimjuyeonstella.png?size=96" width="80" alt="김주연"> | <img src="https://github.com/sjhee21.png?size=96" width="80" alt="소재희"> |
| [jamsadang](https://github.com/jamsadang) | [김주연](https://github.com/kimjuyeonstella) | [소재희](https://github.com/sjhee21) |
