# yura-secret-diary

> 감정 일기장 · Firebase 기반 웹 서비스 · GPT 자동 감정 분석

## 실행 방법

1. 본인 Firebase 프로젝트 만들기 (Auth·Firestore·Storage 활성화)
2. `firebase-config.example.js`를 복사해서 `firebase-config.js`로 이름 변경
3. 본인 Firebase 콘솔의 키를 `firebase-config.js`에 입력
4. 브라우저로 `index.html` 열기 (또는 `firebase deploy --only hosting` 후 배포 URL 접속)

## 기술 스택

- HTML · CSS · JavaScript (Vanilla)
- Firebase (Auth · Firestore · Storage · Hosting · Analytics · Functions)
- OpenAI API (Functions 안에서 호출)

## 배포

🌐 <https://yura-secret-diary.web.app>

## 팀원

- 김유라 (데이터 분석)

또는 팀 프로젝트면:

- 김유라 (데이터 분석)
- 박민수 (서비스 기획)
- 김지혜 (개발)
- 이준호 (데이터 분석)
