<h1> MafiaCamp 🕵🏻‍♂️</h1>

<img src="https://github.com/user-attachments/assets/af23f745-caa8-4c12-a4da-00e25571b105" />

> 배포 링크 <br/> **https://mafiacamp.p-e.kr/**

<br/>
<br/>

<h2>목차</h2>

- [🌱 MafiaCamper 소개](#-mafiacamper-소개)
- [📝 프로젝트 소개](#-프로젝트-소개)
- [💾 주요 기능](#-주요-기능)
  - [관리자 회원가입 및 로그인](#관리자-회원가입-및-로그인)
  - [게임방 개설 및 참가](#게임방-개설-및-참가)
  - [채팅 기능](#채팅-기능)
  - [직업 별 임무 수행](#직업-별-임무-수행)
  - [온라인 상태 표시](#온라인-상태-표시)
  - [소셜 로그인](#소셜-로그인)
- [🏗️ 아키텍처](#️-아키텍처)
- [📚 기술스택](#-기술스택)
- [📞 커뮤니케이션은 이렇게!](#-커뮤니케이션은-이렇게)
- [💻 개발은 이렇게!](#-개발은-이렇게)

<br/>

## 🌱 MafiaCamper 소개

|                               김영현                               |                                노현진                                 |                                 심재성                                 |                                  최경수                                  |
| :----------------------------------------------------------------: | :-------------------------------------------------------------------: | :--------------------------------------------------------------------: | :----------------------------------------------------------------------: |
| <img src="https://github.com/0Chord.png" width="100" height="100"> | <img src="https://github.com/HyunJinNo.png" width="100" height="100"> | <img src="https://github.com/simjaesung.png" width="100" height="100"> | <img src="https://github.com/Gyeongsu1997.png" width="100" height="100"> |
|                [@0Chord](https://github.com/0Chord)                |              [@HyunJinNo](https://github.com/HyunJinNo)               |              [@simjaesung](https://github.com/simjaesung)              |             [@Gyeongsu1997](https://github.com/Gyeongsu1997)             |
|                              Back-end                              |                               Front-end                               |                                Back-end                                |                                 Back-end                                 |

<br/>

## 📝 프로젝트 소개

- 😆 화상 채팅을 통해 온라인으로 마피아 게임에 참여할 수 있게 함 <br/>
- 💖 텍스트 외에도 다양한 비언어적 신호를 바탕으로 마피아 게임의 긴장감을 고조 <br/>
- 🚃 실시간 투표 및 다양한 직업 별 역할 수행을 통해 새로운 차원의 마피아 게임 경험 제공 <br/>

<br/>
<br/>

## 💾 주요 기능

### 관리자 회원가입 및 로그인

![관리자-회원가입](https://github.com/user-attachments/assets/acccfaa3-f055-44a2-90b5-1245f85cc59e)

- 관리자 회원가입 및 로그인을 할 수 있습니다.
- ctrl + .을 누르면 로그인페이지에서 관리자 페이지로 갈 수 있습니다.

<br/>

### 게임방 개설 및 참가

![방만들기](https://github.com/user-attachments/assets/ada66d15-ed44-405e-8676-c645a4a3e6be)

- 사용자는 게임 방을 개설할 수 있습니다.
- 로비에서는 실시간으로 개설된 방 목록을 조회할 수 있고 참가하기 버튼을 눌러서 방에 입장할 수 있습니다.

<br/>

### 채팅 기능

![채팅모습](https://github.com/user-attachments/assets/04df6c23-e81a-4e8e-8bcc-d2888dedf9cd)

- 사용자들은 게임이 시작하기 전과 게임이 진행되는 동안 방에 있는 사람들과 채팅으로 대화를 나눌 수 있습니다.

<br/>

### 직업 별 임무 수행

![직업 정보](https://github.com/user-attachments/assets/2a685eaa-3a67-4dfd-ab17-3975ab18cce1)

- 게임 참여자에게는 시민, 경찰, 의사, 마피아로 구성된 네 가지 직업 중 하나가 부여됩니다.
- 게임 참여자는 자신에게 부여된 직업에 따라 정해진 임무를 수행하며 승리를 위해 투쟁합니다.

<br/>

### 온라인 상태 표시

![유저상태](https://github.com/user-attachments/assets/2bddcb64-4210-4753-a7ff-4ab5abb21621)

- 사용자들은 현재 온라인 상태인 유저의 수와 명단을 확인할 수 있습니다.
- 현재 게임에 참여중인 사용자와 그렇지 않은 사용자를 구분해 표시합니다.

<br/>

### 소셜 로그인

![카카오톡-로그인](https://github.com/user-attachments/assets/1ca88933-5749-4758-961a-99143dbd0d30)

- 사용자는 서비스를 이용하기 위해 로그인을 할 수 있습니다.

<br/>
<br/>

## 🏗️ 아키텍처

![아키텍처](https://github.com/user-attachments/assets/1a81bc52-5a7c-4e79-addb-98e154d412aa)

<br/>
<br/>

## 📚 기술스택

| 분류                 | 기술 스택                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 공통                 | ![](https://img.shields.io/badge/NPM-%23CB3837.svg?logo=npm&logoColor=white) ![](https://img.shields.io/badge/WebRTC-333333?logo=webrtc) ![](https://img.shields.io/badge/Typescript-3178C6?logo=Typescript&logoColor=white) ![](https://img.shields.io/badge/-Prettier-F7B93E?logo=prettier&logoColor=white) ![](https://img.shields.io/badge/ESLint-4B32C3?logo=eslint&logoColor=white) ![](https://img.shields.io/badge/-Jest-%23C21325?logo=jest&logoColor=white) ![](https://img.shields.io/badge/Socket.io-black?logo=socket.io&badgeColor=010101) |
| FE                   | ![](https://img.shields.io/badge/Next.js-000000?logo=Next.js&logoColor=white) ![](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white) ![Zustand](https://img.shields.io/badge/Zustand-443E38?logo=react&logoColor=ffffff) ![](https://img.shields.io/badge/-Zod-FF4154?logo=zod&logoColor=white) ![](https://img.shields.io/badge/React%20Hook%20Form-%23EC5990.svg?logo=reacthookform&logoColor=white) ![](https://img.shields.io/badge/-Framer-0055FF?logo=Framer&logoColor=white)                                    |
| BE                   | ![](https://img.shields.io/badge/NestJS-%23E0234E.svg?logo=nestjs&logoColor=white) ![](https://img.shields.io/badge/TypeORM-FF4716?logo=typeorm&logoColor=white) ![](https://img.shields.io/badge/-RxJS-B7178C?logo=ReactiveX&logoColor=white)                                                                                                                                                                                                                                                                                                           |
| Database             | ![](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white) ![](https://img.shields.io/badge/redis-%23DD0031.svg?logo=redis&logoColor=white)                                                                                                                                                                                                                                                                                                                                                                                               |
| Infrastructure       | ![](https://img.shields.io/badge/Nginx-009639?logo=Nginx&logoColor=white) ![](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![](https://img.shields.io/badge/Github%20Actions-%232671E5.svg?logo=githubactions&logoColor=white) ![](https://img.shields.io/badge/Naver%20Cloud%20Platform-03C75A?logo=naver&logoColor=ffffff)                                                                                                                                                                                                  |
| Collabortation Tools | ![](https://img.shields.io/badge/Figma-%23F24E1E.svg?logo=figma&logoColor=white) ![](https://img.shields.io/badge/-Notion-000000?logo=notion&logoColor=white) ![](https://img.shields.io/badge/-GitHub-181717?logo=github&logoColor=white) ![](https://img.shields.io/badge/-Slack-4A154B?logo=slack&logoColor=white)                                                                                                                                                                                                                                    |

<br/>

## 📞 커뮤니케이션은 이렇게!

- 슬랙 읽었으면 반응하기
- 슬랙 팀 채팅방 알림 필수 켜기
- 언급 당하면 꼭 답해주기
- 언급하기 전에 시간 한번 보기
- 코어타임 내 점심시간(12시 ~ 13시) 제외 1시간 이내 응답

<br/>

## 💻 개발은 이렇게!

- 하루 개발 시작 전 오늘 할 태스크 공유하기
- 개발 마무리 단계 오늘 완료한 태스크 공유하기
- Daily 개발 일지를 작성하여 개발상황 기록하기
  - 오늘 작업 내용, 어려움 등을 공유 환영!
- Sprint 계획은 1주 단위로 실행
- PR 올린거 3명이 전부 코드 리뷰 후 `Merge` 하기
  - 코드 리뷰 컨벤션: 뱅크샐러드
  - [코드 리뷰 in 뱅크샐러드 개발 문화 | 뱅크샐러드](https://blog.banksalad.com/tech/banksalad-code-review-culture/)
- 맨 처음 올라온 PR부터 코드 리뷰 후 `Merge` 하기
- 미리 정해둔 Convention 따르기
- 주 1회 그룹 리뷰 시간과 같이, 학습한 내용 또는 구현 과정에서의 어려움과 해결 과정 등을 공유하는 시간 가지기
- 최대한 코어 타임을 준수하기
  - 그 외 시간에도 작업이 필요하면 하지만 그것을 당연하게 강요하는 분위기 만들지 않기