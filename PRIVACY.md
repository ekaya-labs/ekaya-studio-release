# Ekaya Studio Privacy Policy

Last updated: 2026-12-25. This policy covers the Ekaya Studio desktop app. A Korean version follows.

## Summary

- The app has no telemetry, usage analytics or automatic crash reporting. We do not operate a server that collects data from the app.
- The app does connect to the network on its own for some features, listed below.
- Your data stays on your PC, or on servers and services that you choose.

## Connections made automatically

- **Updates**: checks for and downloads app updates and extension updates from GitHub. The download mode can be changed in Settings.
- **Your connections**: on startup, checks the servers and services you have registered, using the credentials you saved for them.
- **Local network**: looks for Ekaya servers on your network (mDNS).
- **Mini window**: in the installed version it is on by default and starts when you sign in to Windows. If you use Messenger it stays connected to your server even when the main window is closed. You can turn it off in Settings.
- **Feature requests**: features such as Git fetch, the SQL query library, website icons and remote images in documents request data from the relevant hosts.

As with any web request, these hosts can see your IP address.

## When you choose to send data

- **Feedback**: opens GitHub or a Google Form in your browser. Text passed to the Google Form reaches Google when the form opens. **Feedback content is published in a public GitHub repository.** Diagnostic information (app version, OS summary, language, theme, recent errors) is included by default. Automatically collected diagnostics mask email addresses, user folder names, IP addresses, hosts and tokens, but text you write yourself is not masked. Contact details entered in the form are deleted after 90 days.
- **Downloads**: optional components come from GitHub, and local AI models from Hugging Face.
- **AI features**: when you configure an AI provider or agent, your input, the current document name and tool results (which may include database schemas, query results and file contents) are sent to the provider you chose. Their policies apply.
- **Other services** (Google Drive, GitHub, Gitea, databases, SSH, websites you add and so on): data goes to the service you connect. Google Drive access requests permission for your whole Drive and your email address.

## Ekaya server

Messenger, team features and workspaces store data (account, sign-in IP address, messages, files, activity and audit records) on an Ekaya server run by you or your organization. The server operator, not the developer, controls that data. Messages are not end-to-end encrypted. The desktop app reports idle and screen-lock state to show you as away.

## Data on your PC

Settings, caches and logs are stored in `%USERPROFILE%\.ekaya\studio`, drafts and web data in `%LOCALAPPDATA%\com.ekaya.studio`, and passwords, tokens and API keys in the operating system's credential store. **Uninstalling the app does not remove the `.ekaya\studio` folder or stored credentials.** Delete them yourself if you no longer need them.

## Contact

Open an issue at https://github.com/ekaya-labs/ekaya-studio-release/issues

---

# Ekaya Studio 개인정보 처리 안내

최종 수정: 2026-12-25. Ekaya Studio 데스크톱 앱에 적용합니다.

## 요약

- 앱에는 원격 측정, 사용 통계, 자동 오류 보고가 없습니다. 개발자는 앱의 데이터를 모으는 서버를 운영하지 않습니다.
- 일부 기능은 누르지 않아도 네트워크에 접속합니다. 아래에 적습니다.
- 데이터는 사용자의 PC나 사용자가 고른 서버·서비스에 있습니다.

## 자동으로 접속하는 경우

- **업데이트**: GitHub에서 앱과 확장의 새 버전을 확인하고 받습니다. 받는 방식은 설정에서 바꿉니다.
- **등록한 연결**: 시작할 때 저장한 자격 증명으로 등록한 서버와 서비스를 점검합니다.
- **로컬 망**: 같은 망의 Ekaya 서버를 찾습니다(mDNS).
- **미니 창**: 설치판에서는 기본으로 켜져 있고 Windows에 로그인하면 함께 시작합니다. 메신저를 쓰면 본 창을 닫아도 서버에 연결해 둡니다. 설정에서 끌 수 있습니다.
- **기능에 따른 요청**: Git 가져오기, SQL 쿼리 모음, 웹사이트 아이콘, 문서 속 원격 이미지는 해당 호스트에 요청을 보냅니다.

웹 요청이므로 상대 호스트는 IP 주소를 볼 수 있습니다.

## 사용자가 보낼 때

- **피드백**: 브라우저에서 GitHub나 Google 양식을 엽니다. Google 양식에 채워 넣는 글은 양식을 여는 순간 Google에 전달됩니다. **피드백 내용은 공개 GitHub 저장소에 게시됩니다.** 진단 정보(앱 버전, OS 요약, 언어, 테마, 최근 오류)는 기본으로 함께 갑니다. 자동으로 모은 진단 정보는 이메일, 사용자 폴더 이름, IP, 호스트, 토큰을 가리지만 직접 쓴 글은 가리지 않습니다. 양식에 적은 연락처는 90일 뒤 삭제합니다.
- **내려받기**: 선택 구성 요소는 GitHub에서, 로컬 AI 모델은 Hugging Face에서 받습니다.
- **AI 기능**: AI 제공자나 에이전트를 설정하면 입력한 글, 현재 문서 이름, 도구 결과(DB 스키마·조회 결과·파일 내용이 들어갈 수 있음)가 고른 제공자에게 갑니다. 그 제공자의 정책이 적용됩니다.
- **그 밖의 서비스**(Google Drive, GitHub, Gitea, DB, SSH, 등록한 웹사이트 등): 연결한 서비스로 데이터가 갑니다. Google Drive 연결은 드라이브 전체 권한과 이메일 주소를 요청합니다.

## Ekaya 서버

메신저, 팀 기능, 워크스페이스는 사용자나 소속 조직이 운영하는 Ekaya 서버에 데이터(계정, 로그인 IP, 메시지, 파일, 활동·감사 기록)를 저장합니다. 그 데이터는 개발자가 아니라 서버 운영자가 관리합니다. 메시지는 종단간 암호화되지 않습니다. 데스크톱 앱은 자리 비움 표시를 위해 유휴 상태와 화면 잠금을 알립니다.

## PC에 남는 데이터

설정·캐시·로그는 `%USERPROFILE%\.ekaya\studio`, 초안과 웹 데이터는 `%LOCALAPPDATA%\com.ekaya.studio`, 비밀번호·토큰·API 키는 운영체제의 자격 증명 저장소에 있습니다. **앱을 제거해도 `.ekaya\studio` 폴더와 저장한 자격 증명은 남습니다.** 필요 없으면 직접 지우세요.

## 문의

https://github.com/ekaya-labs/ekaya-studio-release/issues 에 남겨 주세요.
