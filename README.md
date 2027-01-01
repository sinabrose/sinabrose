# sinabrose

Windows용 AI 비서 데스크톱 앱 **sinabrose** 배포 저장소입니다.

## 다운로드

- 최신 설치 파일: [Releases (latest)](https://github.com/sinabrose/sinabrose/releases/latest)
- 공식 사이트: [https://sinabrose.com](https://sinabrose.com/?src=gh)

## 설치 전에 확인하세요

**AI는 어떻게 연결하나요?**<br>
Claude, ChatGPT, Gemini, Grok 각 회사의 공식 프로그램을 사용자 컴퓨터에서 실행합니다. 로그인은 각 회사의 화면에서 진행합니다.

**로그인 정보는 어디에 저장되나요?**<br>
각 회사의 프로그램이 사용자 컴퓨터의 전용 폴더(`%APPDATA%\sinabrose`)에 저장합니다.

**대화와 자료가 개발자에게 전송되나요?**<br>
개발자 서버로 전송하지 않습니다. AI에게 전달한 내용은 해당 AI 회사로 전송됩니다. 개발자 서버에서는 위험 사이트 목록과 스토어 자료를 받아 옵니다.

**코드를 확인할 수 있나요?**<br>
암호화하지 않아, 설치 폴더에서 누구나 열어 볼 수 있습니다.

**기존 Claude Code · Codex 설정이 변경되나요?**<br>
별도 폴더를 사용하므로 기존 설정은 그대로 유지됩니다. 앱에서는 새로 로그인하며, 사용자 계정에 저장된 기존 설정은 자동으로 적용되지 않습니다. 다만 업무 폴더로 지정한 폴더에 Claude Code 설정(`.claude`)이 있으면 그 설정은 적용됩니다.

**제거하면 자료도 삭제되나요?**<br>
프로그램만 제거되고, 업무 폴더의 파일과 로그인 정보는 그대로 남습니다. 로그인 정보까지 삭제하려면 제거한 뒤 `%APPDATA%\sinabrose` 폴더를 삭제하세요.

## 설치 안내

1. [최신 릴리스](https://github.com/sinabrose/sinabrose/releases/latest)에서 `sinabrose-setup.exe`를 다운로드합니다. 엣지에서 «일반적으로 다운로드되지 않습니다»가 표시되면 해당 파일 옆의 **«…» → «유지»**를 클릭하고, 이어서 **«자세히 표시» → «그래도 계속»**을 클릭합니다.
2. 설치 파일을 실행할 때 **"Windows의 PC 보호"** 파란색 경고 창이 표시되면 **«추가 정보» → «실행»**을 클릭합니다(아직 코드 서명을 진행하고 있기 때문에 표시되는 경고입니다).
3. 관리자 권한 없이 사용자 폴더(`%LOCALAPPDATA%\Programs\sinabrose`)에 설치되며, 바탕화면과 시작 메뉴에 바로가기가 생성됩니다.
4. 새 버전이 출시되면 앱이 자동으로 확인하며, 설정 메뉴의 «갱신» 단추로 업데이트할 수 있습니다.

## 라이선스

MIT + Commons Clause ([LICENSE](LICENSE))
