# 클라우드에 내 작업 공간 만들고 AI 붙여 보기

AWS에서 서버 한 대를 빌려 웹 서버와 AI API를 실행해 보고, 사용한 자원을 모두 정리한 실습 기록입니다.

## 진행 순서

1. 최고 관리자 계정에 2차 인증을 걸고, 필요한 권한만 준 실습용 사용자를 만들었습니다.
2. 서울 리전에 서버를 만들고, 내 IP에서만 SSH로 접속할 수 있게 했습니다.
3. 서버 안에 Nginx를 설치하고 HTTP 200 응답을 확인했습니다.
4. API 키를 환경변수에 넣고 Gemini API를 호출했습니다.
5. 서버를 껐다 켜서 남는 것과 사라지는 것을 비교했습니다. (보너스)
6. 만든 자원을 모두 삭제하고, 남은 것이 없는지 다시 조회했습니다.

## 문서

| 문서 | 내용 |
|---|---|
| [run-log.md](docs/run-log.md) | 실행한 명령어와 결과, 보너스 비교표 |
| [cleanup-checklist.md](docs/cleanup-checklist.md) | 자원 목록, 정리 확인, 비용 기준 |
| [troubleshooting.md](docs/troubleshooting.md) | 실습 중 만난 오류 3건과 조치 |

## 사용한 환경

- AWS EC2 t3.micro, Ubuntu Server 26.04 LTS, 서울 리전(ap-northeast-2)
- Nginx 1.28.3, Python 3.14.4
- Google Gemini API (gemini-3.8-flash)

API 키와 키 파일은 저장소에 넣지 않았습니다.
