PowerShell은 윈도우에 기본 포함된 명령줄 셸이자 스크립트 언어로, 반복 업무 자동화와 시스템 관리, 파일 처리 등에 널리 활용됩니다. 최근에는 Windows PowerShell 5.1과 별개로 PowerShell 7이 제공되며, 필요 시 WinGet 등으로 설치해 함께 사용할 수 있습니다. [1] [2] [3]

### PowerShell 활용 예시 [1] [2] [4]

| 목적 | 핵심 명령어 | 설명 |
|---|---|---|
| 시스템 정보 확인 | Get-ComputerInfo | BIOS, 메모리, 보안 부팅 등 상세 정보를 한 번에 출력 |
| 파일명 일괄 변경 | Get-ChildItem \| Rename-Item | 특정 문자 치환 등 규칙 기반으로 파일명 일괄 수정 |
| WSL에서 Git 실행 | wsl bash -c "..." | PowerShell에서 WSL(Linux) Git을 호출해 실행 |

### 시스템 정보 확인 방법

Windows 11에서 `Get-ComputerInfo`를 관리자 권한으로 실행하면 OS와 하드웨어의 방대한 정보를 한 번에 확인할 수 있고, 파이프라인과 `Select-Object`로 필요한 항목만 추려 볼 수 있습니다. [2]

### 설치와 버전 참고

- Windows PowerShell 5.1은 기본 제공되며, PowerShell 7은 이를 대체하지 않고 새 디렉터리에 설치되어 공존할 수 있습니다.
- WinGet으로 설치하려면 `winget install --id Microsoft.PowerShell` 형태의 명령을 사용합니다.
- 보안 관점에서 PowerShell은 악성 페이로드에 악용될 수 있으므로, 출처가 불명확한 스크립트 실행은 주의가 필요합니다. [3] [5]

정보출처
[1] DayB, https://blog.naver.com/toruin84/224234487817
[2] 니키, https://blog.naver.com/chogar/224281930523
[3] casemiro, https://cafe.naver.com/embestc/933974
[4] 저녁바람, https://blog.naver.com/lingua/224298740504
[5] 나무위키, https://namu.wiki/w/PowerShell

AI브리핑에서 생성된 결과입니다. 
2026.06.06
실험 단계로 정확하지 않을 수 있어요.
AI브리핑은 참고용으로만 사용하시기 바랍니다.