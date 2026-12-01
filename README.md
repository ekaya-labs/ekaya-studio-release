# Ekaya Studio

Ekaya Studio 데스크톱 앱 다운로드 전용 레포입니다. 소스코드는 이 레포에 없으며, 별도 private 레포에서
빌드되어 여기 [Releases](../../releases)에만 게시됩니다.

마크다운 편집기, Git 익스플로러, 데이터 모델러(ERD), DB 클라이언트, 이미지 스튜디오, 파일 비교,
터미널/RDP, 칸반, 메신저 등을 한 창에서 전환하며 씁니다.

## 다운로드

[최신판](../../releases/latest)에서 플랫폼에 맞는 파일을 받으세요. 판마다 릴리스가 하나씩
(`ekaya-studio-v{버전}`) 있습니다.

| 플랫폼 | 파일 | 무엇 |
|---|---|---|
| Windows | `EkayaStudio_<버전>_x64-setup.exe` | 기본(경량) 설치본. DB 엔진 같은 부품은 필요할 때 받고, 자동 업데이트를 받습니다 |
| Windows | `EkayaStudio_<버전>_x64-all-setup.exe` | 모든 앱을 미리 담은 묶음 설치본(winget이 설치하는 것) |
| Windows | `EkayaStudio_<버전>_x64-offline-setup.exe` | 폐쇄망용. DB 엔진을 담았고 **자동 업데이트를 받지 않습니다**(새 판은 다시 받아 설치) |
| Linux | `.deb` · `.rpm` · `.AppImage` | 배포판에 맞는 것 하나 |
| 서버(웹) | `EkayaStudioWeb-linux-x64.tar.gz` · `EkayaStudioWeb-windows-x64.zip` | 브라우저로 쓰는 서버판 |

macOS 설치본은 지금 내지 않습니다.

### Windows — winget

```
winget install EkayaLabs.EkayaStudio
```

묶음 설치본(`…_x64-all-setup.exe`)을 설치합니다. **winget 첫 등록이 심사 중이라 아직 동작하지 않습니다**
([winget-pkgs#486354](https://github.com/microsoft/winget-pkgs/pull/486354)).
새 판을 게시하면 [`winget-submit.yml`](.github/workflows/winget-submit.yml)이 포인터 승격 뒤 winget-pkgs에 PR을 냅니다(병합은 winget 검토자).

## 자동 업데이트

설치된 앱은 고정 릴리스 `ekaya-studio-latest`의 `latest.json`으로 새 판을 확인합니다. 새 판을 게시하면
[`promote-on-publish.yml`](.github/workflows/promote-on-publish.yml)이 이 포인터를 그 판으로 옮깁니다.

아래 고정 릴리스는 지우지 않습니다.

| 태그 | 무엇 |
|---|---|
| `ekaya-studio-latest` | 자동 업데이트 포인터 |
| `ekaya-studio-components` | 앱이 받는 부품(사이드카) 창고 |
| `ekaya-studio-extensions` | 확장 스토어 창고 |
| `devvault-latest` | 옛 이름(DevVault) 시절 설치본이 보는 포인터. 그 설치본이 새 이름으로 넘어오는 다리라 남겨 둡니다 |

## 샘플 파일

앱에서 바로 열어 볼 수 있는 프로젝트 파일 샘플은 [`apps/`](apps/)에 있습니다(WBS·Data Modeler).

## 문의 · 제보

- 버그 제보와 기능 제안: [Issues](../../issues/new/choose)
- 사용법 질문, 아이디어, 사용례: [Discussions](../../discussions)

### 구글 폼으로 보낸 제보 (GitHub 계정이 없을 때)

앱의 「계정 없이 보내기」는 구글 폼을 엽니다. 폼으로 받은 제보는 매시간 이 저장소의 이슈(질문은 Discussions Q&A)로 옮겨집니다.

- 연락처(이메일)는 **옮기지 않습니다.** 답장 용도로만 쓰고 90일 뒤 삭제합니다.
- 본문의 사용자 경로·IP·긴 토큰은 가려서 올립니다.
- 본문에 이메일·전화번호가 있거나 스팸으로 보이는 제보는 자동으로 올리지 않고 보류한 뒤 담당자가 확인합니다.
- 옮기는 스크립트: [`.github/feedback-sync/`](.github/feedback-sync), 워크플로: [`feedback-sync.yml`](.github/workflows/feedback-sync.yml).
