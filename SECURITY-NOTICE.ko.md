# APO 보안 안내

보안 심사 담당자를 위한 문서입니다. Windows 데스크톱 버전(APO.exe) v153 기준입니다.

**APO 는 무엇인가.** FortiGate 방화벽 정책을 점검하는 Windows 프로그램 하나입니다. 브라우저에 로컬 화면을 열고 `127.0.0.1:5000` 에서만 접속을 받습니다. 자료는 APO 가 연 브라우저에만 보여 줍니다. 분석은 모두 사용자의 PC 에서 합니다. 계정이나 가입이 필요 없습니다.

**읽는 것**
- 사용자가 고른 FortiGate 설정 백업과 정책 사용량 CSV
- 선택 사항으로, 사용자가 실행할 때 FortiGate 의 HTTPS REST API 에서 같은 자료

**저장하는 것과 위치.** APO.exe 가 있는 폴더에 저장합니다.

| 파일 | 내용 |
| --- | --- |
| `apo_devices.db`, `imports`, `exports` | 설정 원문, 사용량, IP 대역, 고객사 이름, 변경 기록, 장비 인증서 지문 |
| `license.dat`, `license.state` | 라이선스 키, 만료일이 있는 라이선스에서 마지막으로 확인한 날짜 |
| `apo_settings.json`, `branding.json` | 설정과 보고서 표시 이름 |
| `updates` | 받은 업데이트 |

`%LOCALAPPDATA%\APO` 에는 브라우저가 APO 를 여는 데 쓰는 무작위 값 `access_token` 이 있습니다. APO 폴더에 쓸 수 없으면 설정과 업데이트도 그곳에 저장합니다. APO 는 이 파일을 암호화하지 않습니다. 방화벽 백업처럼 다뤄 주세요. 암호화된 디스크의, 본인만 열 수 있는 폴더를 권합니다. FortiGate API 토큰은 메모리에만 두고 이 파일들에 쓰지 않습니다.

**접속하는 때**

| 대상 | 시점 |
| --- | --- |
| 사용자의 FortiGate (HTTPS) | 연결 확인, 가져오기, 변경 적용을 실행할 때 |
| github.com (HTTPS) | 업데이트 버튼을 누를 때만. 공개 파일을 받으며 설정을 올리지 않습니다 |
| choiceguidelab.com | 구매 버튼을 누를 때만. 브라우저로 엽니다 |

사용 통계를 보내지 않습니다. 라이선스 키는 인터넷 없이 확인합니다. 폐쇄망에서는 파일을 직접 올리고, 업데이트는 다른 PC 의 `updates` 폴더를 복사해 넣습니다.

**FortiGate 권한.** 파일을 올려 쓰면 필요 없습니다. API 를 쓸 때는 전용 REST API 관리자를 만들고, Trusted Hosts 를 사용하는 PC 로 제한하고, 끝나면 지우세요.

| 작업 | 권한 |
| --- | --- |
| 설정 가져오기 | Administrator Users 와 Maintenance: 읽기/쓰기. 나머지: 읽기. CLI Execute: 켬. 권한이 넓다면 백업 파일을 올리세요 |
| 정책 비활성화, 주소 객체 변경 | Firewall: 읽기/쓰기. 나머지: 읽기. Execute: 끔 |

APO 가 장비에 쓰는 작업은 이 두 가지뿐이고, 사용자가 확인한 뒤에만, 라이선스가 있을 때만 씁니다. TLS 인증서 확인은 기본으로 켜져 있습니다. 켜 두려면 FortiGate 에 공인 인증기관이 발급한 인증서가 있어야 합니다. 자체 서명 인증서 때문에 확인을 끄면, APO 는 인증서 지문을 보여 주고 사용자가 확인한 뒤에만 API 토큰을 보냅니다. 확인한 결과는 그 장비와 이후의 백업에 기억하고, 인증서가 바뀌면 다시 묻습니다. 여러 조직을 관리한다면 장비마다 고객사를 정해 주세요. 그래야 이름이 같은 장비를 구별합니다.

**파일이 진짜인지 확인하는 법**
1. https://github.com/choiceguidelab/apo-public/releases/latest 에서 `APO.exe` 와 `SHA256SUMS.txt` 를 받습니다.
2. PowerShell 에서 `Get-FileHash .\APO.exe -Algorithm SHA256` 을 실행합니다.
3. 결과를 `SHA256SUMS.txt` 의 값과 비교합니다. 다르면 실행하지 마세요.

APO.exe 에는 Windows 코드 서명이 없어 "알 수 없는 게시자" 안내가 나올 수 있습니다. APO 안에서 받은 업데이트는 실행 전에 RSA-3072 서명과 SHA-256 값을 확인합니다.

**문의:** choiceguidelab@gmail.com
