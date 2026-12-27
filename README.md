# leave_front

직원이 휴가를 신청하고 현황을 보며, 관리자가 직원·휴가·휴일을 관리하는 **휴가 관리 시스템의 화면**입니다. API 서버는 별도 저장소(비공개)에 있습니다.

## 주요 기능

| 대상 | 기능 |
|---|---|
| 모든 직원 | 휴가 신청·취소, 휴가 현황, 전 직원 휴가와 생일 달력, 비밀번호 변경, 매뉴얼 내려받기 |
| 관리자 | 직원 관리, 휴가 관리, 휴가 기록, 휴일 관리, 엑셀 파일로 한 번에 등록 |

DB 장애로 서버가 미리 저장해 둔 자료(스냅샷)로 응답하면, 화면도 조회 전용으로 바뀝니다.

## 기술 스택

- Vue 2, Vue Router, Vuex, Vuetify
- axios, xlsx-color
- webpack

## 시작하기

**필요한 것:** Node.js 16.17.0, npm 9.2.0, `localhost:3000`에서 실행 중인 API 서버

```bash
npm install
npm run start
```

`http://localhost:8080`에서 열립니다. `/api`로 시작하는 요청은 개발 서버가 API 서버로 전달합니다. 주소를 바꾸려면 [config/index.js](config/index.js)의 `proxyTable`을 고칩니다.

### 빌드

```bash
npm run build
```

결과는 저장소 폴더 안이 아니라 **바로 바깥의 `build` 폴더**에 만들어집니다.

## 폴더 구조

| 위치 | 내용 |
|---|---|
| `src/views/login/` | 로그인, 비밀번호 초기화 |
| `src/views/leave/` | 휴가 신청·현황·달력, 관리자 화면 |
| `src/apis/` | API 호출, 응답 처리, 엑셀 |
| `src/store/` | 로그인 정보 등 화면 상태(Vuex) |
| `src/components/` | 공통 버튼과 입력칸 |
