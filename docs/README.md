<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=531B29&height=180&section=header&text=GrimGate&fontSize=65&fontColor=FFFFFF" width="100%" alt="GrimGate" />

### 문 너머 공포가 당신을 기다립니다.

공포 방탈출 테마 예약 · 커뮤니티 웹 플랫폼

![Award](https://img.shields.io/badge/Award-최우수팀-8B2635?style=flat-square)
![Java](https://img.shields.io/badge/Java-17-343434?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-531B29?style=flat-square&logo=springboot&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-343434?style=flat-square&logo=nextdotjs&logoColor=white)

<img width="100%" alt="GrimGate 서비스 화면" src="https://github.com/user-attachments/assets/6ec6f3d0-f688-421a-9a8c-e15e3d97b2a5" />

[Frontend Repository](https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team9_FE) · [Backend Repository](https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team9_BE) · [ERD](https://dbdiagram.io/d/6a0349de7a923b947291bd60) · [API Docs](https://docs.google.com/spreadsheets/d/1k34WC1Kcj4GGapumP9v9f53It2kO6vYguhrMVqFbh6A/edit?gid=248867899#gid=248867899)

</div>

---

## Contents

[01. 서비스 소개](#01-서비스-소개) · [02. 팀 소개](#02-팀-소개) · [03. 주요 기능](#03-주요-기능) · [04. 기술 스택](#04-기술-스택) · [05. 시스템 설계](#05-시스템-설계) · [06. UI Design](#06-ui-design) · [07. 향후 개선사항](#07-향후-개선사항)

## 01. 서비스 소개

**GrimGate**는 공포 방탈출 테마 탐색부터 예약·결제, 후기 작성, 메이트 모집까지 한곳에서 제공하는 통합 플랫폼입니다.

### 서비스 목적

- 공포 방탈출 테마 탐색부터 예약·결제까지 한 번에 완료
- 후기와 메이트 모집을 통해 공포 방탈출 커뮤니티 허브 구축

### 타겟 사용자

- 방탈출 입문자부터 마니아층까지 (주 10~30대)
- 혼자 또는 그룹으로 방탈출을 즐기는 사용자
- 함께 참여할 메이트가 필요한 솔로 플레이어
- 성공률·공포지수·클리어 기록에 관심 있는 사용자

### 핵심 차별점

| 기록 관리 | 게임화 | 커뮤니티 | AI 추천 |
| :--- | :--- | :--- | :--- |
| 공포지수·성공률·최단 클리어 기록 | 업적 및 칭호 시스템 | 메이트 모집 게시판 | 조건 맞춤 테마 추천 챗봇 |

## 02. 팀 소개

<div align="center">

| <a href="https://github.com/Lee1sd"><img src="https://github.com/Lee1sd.png" width="100" alt="이건희" /></a> | <a href="https://github.com/sdg3729"><img src="https://github.com/sdg3729.png" width="100" alt="노윤희" /></a> | <a href="https://github.com/SooBin111"><img src="https://github.com/SooBin111.png" width="100" alt="박수빈" /></a> | <a href="https://github.com/Keunbyeol931"><img src="https://github.com/Keunbyeol931.png" width="100" alt="전큰별" /></a> | <a href="https://github.com/sangjin025"><img src="https://github.com/sangjin025.png" width="100" alt="유상진" /></a> |
| :---: | :---: | :---: | :---: | :---: |
| **[이건희](https://github.com/Lee1sd)** | **[노윤희](https://github.com/sdg3729)** | **[박수빈](https://github.com/SooBin111)** | **[전큰별](https://github.com/Keunbyeol931)** | **[유상진](https://github.com/sangjin025)** |
| 후기·전체 테마<br>AI 추천 | 결제·예약 | 로그인·회원가입<br>마이페이지 | 메이트 모집<br>게임 구현 | 프론트엔드 |

</div>

## 03. 주요 기능

| 기능 | 설명 |
| :--- | :--- |
| 테마 탐색 · 예약 | 지역·지점·날짜·시간 선택부터 결제까지 통합 제공 |
| 빠른 예약 | 당일~모레 기준 잔여 시간 즉시 예약 |
| AI 테마 추천 | Gemini API 기반 조건 맞춤 챗봇 추천 |
| 후기 시스템 | 별점·공포도·태그·스포일러 자동 가림 처리 |
| 메이트 모집 | 커뮤니티 게시판에서 팀원 모집 및 참여 |
| 업적 · 칭호 | 성공률 기반 자동 칭호 부여 및 9종 업적 |
| 마이페이지 | 예약·후기·활동 내역·프로필 통합 관리 |
| 미니게임 | 공포 분위기의 클릭 기반 체험 콘텐츠 |
| 알림 | 예약 임박·업적 달성·커뮤니티 실시간 알림 |

> **칭호 시스템** · 쫄보 → 일반인 → 강심장 → 오컬트 동호회장 → 퇴마사

## 04. 기술 스택

**Frontend**  
![Next.js](https://img.shields.io/badge/Next.js-531B29?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-531B29?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-531B29?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-531B29?style=flat-square&logo=tailwindcss&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-531B29?style=flat-square)
![Axios](https://img.shields.io/badge/Axios-531B29?style=flat-square&logo=axios&logoColor=white)

**Backend**  
![Java 17](https://img.shields.io/badge/Java%2017-343434?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-343434?style=flat-square&logo=springboot&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-343434?style=flat-square&logo=gradle&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring%20Security-343434?style=flat-square&logo=springsecurity&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-343434?style=flat-square)

**Database**  
![MySQL](https://img.shields.io/badge/MySQL-531B29?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-531B29?style=flat-square&logo=redis&logoColor=white)

**Authentication**  
![JWT](https://img.shields.io/badge/JWT-343434?style=flat-square&logo=jsonwebtokens&logoColor=white) ![Google OAuth](https://img.shields.io/badge/Google%20OAuth-343434?style=flat-square&logo=google&logoColor=white)

**Infrastructure & Storage**  
![Nginx](https://img.shields.io/badge/Nginx-343434?style=flat-square&logo=nginx&logoColor=white) ![AWS EC2](https://img.shields.io/badge/AWS%20EC2-531B29?style=flat-square&logo=amazonec2&logoColor=white) ![AWS S3](https://img.shields.io/badge/AWS%20S3-531B29?style=flat-square&logo=amazons3&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-531B29?style=flat-square&logo=githubactions&logoColor=white)

**External API**  
![Gemini API](https://img.shields.io/badge/Gemini%20API-343434?style=flat-square&logo=googlegemini&logoColor=white) ![Toss Payments (Test)](https://img.shields.io/badge/Toss%20Payments%20%28Test%29-343434?style=flat-square)

**Documentation**  
![Swagger UI](https://img.shields.io/badge/Swagger%20UI-531B29?style=flat-square&logo=swagger&logoColor=white)

## 05. 시스템 설계

### System Architecture

<img width="100%" alt="GrimGate 시스템 아키텍처" src="https://github.com/user-attachments/assets/9e5064bf-19e5-494b-bbf6-4b1d4efe801b" />

### ERD & API Documentation

| 문서 | 링크 |
| :--- | :--- |
| ERD | [데이터베이스 설계 보기](https://dbdiagram.io/d/6a0349de7a923b947291bd60) |
| API 명세 | [API 명세서 보기](https://docs.google.com/spreadsheets/d/1k34WC1Kcj4GGapumP9v9f53It2kO6vYguhrMVqFbh6A/edit?gid=248867899#gid=248867899) |

## 06. UI Design

| 메인 | 마이페이지 | 메이트 모집 |
| :---: | :---: | :---: |
| <img width="100%" alt="메인" src="https://github.com/user-attachments/assets/36ccf87e-9264-49c5-ac45-cffb03a0311c" /> | <img width="100%" alt="마이페이지" src="https://github.com/user-attachments/assets/172ad449-9a69-4b6b-b9da-e581c46aedd9" /> | <img width="100%" alt="메이트 모집" src="https://github.com/user-attachments/assets/06e282c4-72d9-435e-b8be-37de349b6d2f" /> |

## 07. 향후 개선사항

- 공포 방탈출 외 일반·SF·판타지 등 다양한 장르 테마 확장
- 실시간 채팅 기반 메이트 모집 고도화
- 가맹점 관리하는 시스템 확장하여 상품화(정산, 수월한 예약 시스템 등)


<img src="https://capsule-render.vercel.app/api?type=waving&color=531B29&height=90&section=footer" width="100%" alt="GrimGate footer" />

</div>
