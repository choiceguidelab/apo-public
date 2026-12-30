# APO: FortiGate policy audit and IP address migration

[한국어 요약](#한국어-요약)

APO reads a FortiGate backup and tells you which policies to disable, review or keep, with the reason for each one. It also finds every place an IP range is used and prepares the change to a new one.

It is a single Windows program that runs on your PC. There is nothing to install and no account to create.

**[Download APO.exe](https://github.com/choiceguidelab/apo-public/releases/latest/download/APO.exe)** · [See what it does](https://choiceguidelab.com/apo/) · [Release notes](https://github.com/choiceguidelab/apo-public/releases) · [Buy a licence](https://choiceguidelab.com/apo-buy/)

![Results for the demo firewall: 13 of 14 policies need action, each with a grade, a reason and what to do](img/overview.png)

## Try it without your own config

1. Download and run `APO.exe`. A browser tab opens at `http://127.0.0.1:5000`.
2. Click **Open this example**. APO loads a made-up firewall with 14 policies and grades it.
3. When you are ready, drop your own backup file on the first screen.

**Windows may warn you**, because the file has no code-signing certificate. Check it before you run it:

```powershell
Get-FileHash .\APO.exe -Algorithm SHA256
```

The value must match the `APO.exe` line in [SHA256SUMS.txt](https://github.com/choiceguidelab/apo-public/releases/latest/download/SHA256SUMS.txt). If it does, choose **More info → Run anyway**. If your browser blocks the download, choose **Keep** in its downloads list.

## Clean up policies

- Every policy gets a grade and a written reason: any-to-any, unused, expired schedule, Telnet or FTP, temporary with no ticket, already disabled.
- Findings become a work list in the order to do them, with FortiGate commands you can copy.
- A policy is called shadowed only when one policy above it covers everything it could match. Policies APO cannot decide are listed with the reason.
- Add the policy list CSV from the FortiGate GUI and APO also uses hit counts and last-used dates. Without it, APO says "usage unknown", not "unused".

![Action plan with a copyable command for a shadowed policy](img/action-plan.png)

## Move an IP range

1. Enter the old range. APO lists every place it finds the range in the backup.
2. Type the new addresses, or paste a list from a spreadsheet.
3. Review each line that will change. Changes that could cut off your own admin access are flagged.
4. Choose how to apply it: an edited backup file, or commands that change the address objects, with rollback commands.

APO runs the commands against a copy of your backup first. It shows them only if the result is the change you asked for.

## Also included

- Compare two backups and see what changed.
- Check FortiOS 7.2 and later against published vulnerabilities and known bugs.
- Take a sample of APO's findings, check them on your firewall, and see how often APO was right on your own rules.
- Work in English or Korean.

## Free and paid

There is one download. The free edition has no time limit. A licence adds two things: **exporting reports**, and **letting APO apply changes to the firewall**.

| | Free | Single organisation | MSP / Consultant |
|---|---|---|---|
| Findings, reasons, work list, commands to copy | ✔ | ✔ | ✔ |
| IP migration: new config file, commands, change list | ✔ | ✔ | ✔ |
| Compare backups, FortiOS advisories, accuracy check | ✔ | ✔ | ✔ |
| **Export:** Excel audit report, policy tables, backup comparison | – | ✔ | ✔ |
| **Export:** configuration review evidence for auditors | – | ✔ | ✔ |
| **Export:** action plan as CSV or Postman collection, results of applied changes | – | ✔ | ✔ |
| **Apply to the firewall:** disable the policies you select | – | ✔ | ✔ |
| **Apply to the firewall:** change address objects | – | ✔ | ✔ |
| Use for all your client organisations | – | – | ✔ |
| Reports for many devices at once, up to 50 uploaded configs | – | – | ✔ |
| Your company name on reports | – | – | ✔ |
| **Price, one-time** | **$0** | **$199** | **$699** |

You can open a **sample Excel report** inside the app before you buy. A licence is for one named person, on any machine they work from. It includes one year of updates, and the versions released in that year keep working with your key.

The free edition is for personal, educational and internal business use. See [LICENSE.md](LICENSE.md) and the [licence agreement](EULA.md).

## Questions

**Do I have to connect APO to my firewall?** No. A backup file is enough for the audit and the migration.

**Which policies does the shadow check cover?** IPv4 firewall policies on one device. Routing and NAT are not modelled.

**What does APO need to change address objects itself?** A licence, FortiOS 7.0 or later, and a REST API administrator with read/write access to Firewall and read access to everything else. You can undo the address changes from APO.

**What does APO store, and when does it connect?** See the [security notice](SECURITY-NOTICE.md).

## Support

choiceguidelab@gmail.com. Please do not send your configuration file.

APO is made by ChoiceGuideLab. It is not affiliated with or endorsed by Fortinet. FortiGate and FortiOS are trademarks of Fortinet, Inc.

---

## 한국어 요약

APO 는 FortiGate 백업 파일을 읽어 끌 정책, 검토할 정책, 둘 정책을 이유와 함께 알려 줍니다. 옛 IP 대역이 쓰이는 곳을 찾아 새 대역으로 바꾸는 일도 준비합니다. 설치가 필요 없는 윈도 프로그램 하나이고, 화면은 한국어를 지원합니다.

**시작하기**

1. [APO.exe 를 내려받아](https://github.com/choiceguidelab/apo-public/releases/latest/download/APO.exe) 실행하면 브라우저에 화면이 열립니다.
2. **이 예시 열기**를 누르면 설정 파일 없이도 결과를 볼 수 있습니다.
3. 코드 서명이 없어 윈도가 경고할 수 있습니다. 실행하기 전에 파일의 SHA-256 이 [SHA256SUMS.txt](https://github.com/choiceguidelab/apo-public/releases/latest/download/SHA256SUMS.txt) 와 같은지 확인하세요.

**무료**: 정책 점검, 이유, 할 일 목록과 명령 복사, IP 대역 변경(새 설정 파일과 명령), 백업 비교, FortiOS 권고 확인

**유료**: ① 엑셀 보고서, 감사 증적, 조치 목록 **내보내기** ② 정책 비활성화와 주소 객체 변경을 APO 가 **장비에 직접 적용**

| 라이선스 | 가격(한 번 결제) | 범위 |
|---|---|---|
| 단일 조직 | $199 | 한 조직의 방화벽 |
| MSP · 컨설턴트 | $699 | 모든 고객사, 여러 장비 일괄 보고, 보고서에 회사 이름 |

소개: [choiceguidelab.com/apo](https://choiceguidelab.com/apo/ko.html) · 보안 안내: [SECURITY-NOTICE.ko.md](SECURITY-NOTICE.ko.md) · 구매: [choiceguidelab.com/apo-buy](https://choiceguidelab.com/apo-buy/) · 문의: choiceguidelab@gmail.com
