# MissionBoard

글을 작성하고 댓글을 달 수 있는 브라우저 게시판 실습 프로젝트입니다. HTML·CSS·JavaScript로 구성했고, 게시물은 별도 서버 없이 현재 브라우저에 저장됩니다.

## 실행 화면

![예시 게시글과 댓글이 표시된 MissionBoard 실제 실행 화면](docs/missionboard-board.png)

*공개 코드를 실행해 예시 글 두 건과 댓글을 등록한 화면입니다.*

<details>
<summary>글쓰기 화면 보기</summary>

![MissionBoard의 인라인 글쓰기 화면](docs/missionboard-compose.png)

</details>

## 아키텍처

```mermaid
flowchart LR
    U["게시판 UI<br/>index.html · styles.css"]
    P["팝업 작성<br/>boardRegPop.html"]
    JS["화면 로직<br/>script.js · utils.js"]
    S["저장 API<br/>storage.js"]
    DB[("브라우저 localStorage")]
    U -->|"작성 · 검색 · 댓글"| JS
    P -->|"작성 내용 전달"| JS
    JS -->|"목록 렌더링"| U
    JS <-->|"불러오기 · 저장"| S
    S <-->|"JSON"| DB
```

검색은 브라우저에서 처리하며, 새로고침할 때 같은 주소의 로컬 저장소에서 게시물을 다시 불러옵니다. 작성자 선택은 실습용이며 실제 계정 인증이나 기기 간 동기화를 제공하지 않습니다.

## 로컬 실행

1. 저장소를 내려받아 프로젝트 폴더에서 `python -m http.server 8000 --bind 127.0.0.1`을 실행합니다.
2. 브라우저에서 `http://127.0.0.1:8000/`에 접속합니다.
3. 상단에서 예시 작성자를 선택한 뒤 글을 등록하고, 목록에서 댓글·검색·수정·삭제를 확인합니다.

민감정보 입력이나 다중 사용자 운영을 위한 서비스가 아닙니다.
