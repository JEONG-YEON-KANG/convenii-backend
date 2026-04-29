# convenii
![image](https://github.com/user-attachments/assets/7727b31f-ca66-4163-bc98-e302ce58dccb)
> 팀 프로젝트로 진행한 편의점 행사 정보 제공 서비스입니다.
> 본 저장소는 원본 Organization 저장소를 fork하여 개인 포트폴리오 목적으로 정리한 저장소이며,
> README는 프로젝트 전체 개요와 제가 담당한 백엔드 구현 내용을 중심으로 작성했습니다.

---

## 프로젝트 개요
'convenii'는 여러 편의점의 할인 및 행사 정보를 통합하여 제공하는 편의점 행사 정보 서비스입니다.

사용자는 편의점 별 행사 상품을 조회하고, 상품 검색, 리뷰 작성, 북마크 기능을 사용할 수 있습니다.
관리자는 상품 및 행사 정보를 등록/수정/삭제할 수 있으며, 사용자와 관리자의 권한을 분리하며 API 접근 정책을 관리했습니다.

본 서비스는 크롤링 기반 자동 수집 서비스가 아니라, 관리자가 등록한 편의점 상품 및 행사 데이터를 기반으로 사용자에게 정보를 제공하는 구조로 설계되었습니다.

---

## 프로젝트 기간
```text
23.02 ~ 23.04
```
---

## 주요 기능

### User

- 회원가입 / 로그인
- 이메일 인증 번호 발급 및 확인
- 비밀번호 변경
- 내 정보 조회 및 회원 탈퇴
- 전체 상품 조회
- 특정 상품 상세 조회
- 편의점 별 행사 상품 조회
- 상품 검색
- 상품 리뷰 조회 및 작성
- 상품 북마크 등록/조회/삭제

### Admin

- 상품 등록
- 상품 수정
- 상품 삭제
- 관리자 권환 기반 API 접근 제어

---

## 아키텍처
![image](https://github.com/user-attachments/assets/0ee3d9b3-ff3b-417f-a777-08d041f171e5)

---

## 기술 스택

### 🧠 Backend
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/express-000000?style=for-the-badge&logo=express&logoColor=white)

### 🗄 DB / Cache
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DD0031?style=for-the-badge&logo=redis&logoColor=white)

### 🔐 Auth
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![bcrypt](https://img.shields.io/badge/bcrypt-003A8F?style=for-the-badge)

---

## API 예시

- POST /account/login
- GET /product/all
- POST /bookmark/product/:productIdx
- POST /account/verify-email/send

---

## 담당 역할

본 프로젝트에서 백엔드 초기 아키텍처 설계와 계정/인증 도메인을 중심으로 주요 기능 구현을 담당했습니다.

- Express 기반 Router / Middleware / Module 구조를 구성하고, 공통 query module과 wrapper를 통해 API 처리 흐름을 정리했습니다.
- JWT를 활용해 로그인 성공 시 토큰을 발급하고, 인증이 필요한 API에서 요청 헤더의 토큰을 검증하는 미들웨어를 구성했습니다.
- bcrypt를 적용해 비밀번호를 암호화하고, 회원가입 / 로그인 / 내 정보 조회 / 회원 탈퇴 / 비밀번호 변경 API를 구현했습니다.
- nodemailer를 활용해 이메일 인증 번호 발송 모듈을 구성하고, 회원가입 및 비밀번호 찾기 과정의 이메일 인증 흐름을 구현했습니다.
- Redis TTL을 활용해 인증 번호를 일정 시간 후 자동 만료되도록 관리하여, 불필요한 DB 저장과 만료 데이터 관리 부담을 줄였습니다.
- 로그인 사용자 기준으로 상품 북마크 등록 / 조회 / 삭제 API를 구현했습니다.
- 프론트엔드와의 협업을 위해 RESTful API 명세를 작성하고, 요청/응답 스키마와 공통 에러 응답 형식을 정리했습니다.

---

## 트러블슈팅

### 이메일 인증 코드 저장 방식 개선

#### Problem

회원가입 및 비밀번호 변경 과정에서 이메일 인증 코드가 필요했습니다.
하지만 인증 코드는 짧은 시간 동안만 유효한 휘발성 데이터이기 때문에,
DB에 저장할 경우 불필요한 쓰기 작업과 만료 데이터 관리 부담이 발생할 수 있었습니다.

#### Solution

'nodemailer'를 활용해 인증 번호를 이메일로 발송하고,
인증 번호는 DB가 아닌 Redis에 TTL과 함께 저장했습니다.

이를 통해 일정 시간이 지나면 인증 번호가 자동으로 만료되도록 처리했습니다.

#### Result

- 불필요한 DB 저장 방지
- 인증 코드 만료 처리 자동화
- 휘발성 데이터 관리 로직 단순화

---

## 실행 방법

### 1. 패키지 설치

```bash
npm install
```

___

### 2. 환경 변수 설정

루트 디렉토리에 '.env' 파일을 생성합니다.
보안상 실제 값은 포함하지 않으며, 아래 구조를 참고하여 설정합니다.

```env
DB_USER=
DB_PASSWORD=
DB_HOST=
DB_DATABASE=
DB_PORT=

DB_REDIS_PORT=
DB_REDIS_PASSWORD=

HTTP_PORT=

SECRET_KEY=

EMAIL_HOST=
EMAIL_PORT=
EMAIL_USER=
EMAIL_SECURE=
EMAIL_PASSWORD=

AWS_REGION=
AWS_ACCESSKEYID=
AWS_SECRETACCESSKEY=
AWS_BUCKET=
```

---

### 3. 서버 실행

```bash
node server.js
```

---

## 실행 시 주의사항

현재 해당 서버가 종료된 상태로 인해 로컬 환경에서는 DB 및 Redis 연결이 불가능하여,
회원가입, 로그인, 상품 조회 등 데이터 기반 기능은 정상 동작하지 않을 수 있습니다.

다만 전체적인 API 구조와 인증 및 캐시 설계는 코드로 확인할 수 있습니다.




