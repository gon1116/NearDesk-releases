# NearDesk

같은 네트워크(LAN)의 Windows PC를 브라우저로 원격 제어하는 프로그램입니다.
제어할 PC에 설치하면, 다른 기기의 브라우저에서 화면을 보고 마우스·키보드로 조작할 수 있습니다.

**[최신 버전 내려받기 →](https://github.com/gon1116/NearDesk-releases/releases/latest)**

- 지원: Windows 10 / 11 (64비트)
- 이 저장소에는 설치 파일만 올립니다. 소스 코드는 없습니다.
- LAN 전용입니다. 인터넷을 거친 접속은 지원하지 않습니다.

## 설치 (제어할 PC)

1. [Releases 최신 버전](https://github.com/gon1116/NearDesk-releases/releases/latest)에서
   `NearDesk.zip`을 내려받아 압축을 풉니다.
2. `NearDesk\install.bat`을 **마우스 오른쪽 → 관리자 권한으로 실행**합니다.
   - 설치 위치: `C:\Program Files\NearDesk\`
   - 서비스: `NearDeskSvc` (부팅 시 자동 시작)
   - 방화벽: TCP 9999 인바운드 허용 (같은 서브넷, 개인·도메인 네트워크)
3. 접속 토큰은 서비스가 처음 시작될 때 `C:\ProgramData\NearDesk\.token`에 만들어집니다.
   이 폴더는 관리자만 읽을 수 있으니, 관리자 권한 명령 창에서 확인합니다.
   ```
   type C:\ProgramData\NearDesk\.token
   ```

네트워크 프로필이 "공용"이면 방화벽 규칙이 적용되지 않아 접속되지 않습니다. "개인"으로 바꿔 주세요.

## 접속 (다른 기기)

브라우저에서 `http://<제어할 PC의 IP>:9999/`를 열고 토큰을 입력합니다.

## 업데이트·점검 스크립트 (제어할 PC, 관리자 명령 창)

명령을 손으로 치지 않도록 스크립트로 받아 실행합니다.

```
cd %USERPROFILE%\Downloads
curl.exe -fLO https://github.com/gon1116/NearDesk-releases/releases/latest/download/nd-update.bat
curl.exe -fLO https://github.com/gon1116/NearDesk-releases/releases/latest/download/nd-check.bat
```

- `nd-update.bat`: 최신 `NearDesk.zip`을 받아 압축을 풀고 `install.bat`을 실행합니다.
- `nd-check.bat`: 서비스·프로세스·9999 포트·네트워크·방화벽·로그·토큰을 한 번에 모아
  화면에 보여 주고 `nd-check-result.txt`로 저장합니다. 결과에 토큰이 들어 있으니 공유에 주의하세요.

## 제거

`NearDesk\uninstall.bat`을 관리자 권한으로 실행합니다.
토큰과 로그(`C:\ProgramData\NearDesk\`)는 남겨 두니, 필요 없으면 직접 지웁니다.
