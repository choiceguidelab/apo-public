# APO Security Notice

For security reviewers. Applies to the Windows desktop version (APO.exe), v153.

**What APO is.** A single Windows program that reviews FortiGate firewall policies. It opens a local web page in your browser and listens on `127.0.0.1:5000` only. It shows your data only to the browser that APO opened. All analysis runs on your PC. No account or sign-up is needed.

**What it reads**
- FortiGate configuration backups and policy usage CSV files that you choose.
- Optionally, the same data from your FortiGate over its HTTPS REST API, when you start it.

**What it stores, and where.** Files are kept in the folder that contains APO.exe:

| File | Content |
| --- | --- |
| `apo_devices.db`, `imports`, `exports` | Configuration text, usage data, address ranges, customer names, change records, device certificate fingerprints |
| `license.dat`, `license.state` | License key, and the last date seen for a license with an expiry date |
| `apo_settings.json`, `branding.json` | Settings and report branding |
| `updates` | Downloaded updates |

`%LOCALAPPDATA%\APO` holds `access_token`, a random value that lets your browser open APO. Settings and updates also go there if the APO folder is not writable. These files are not encrypted by APO. Treat the folder like a firewall backup: keep it on an encrypted disk, in a folder only you can open. FortiGate API tokens are kept in memory and are not written to these files.

**When it connects**

| Destination | When |
| --- | --- |
| Your FortiGate (HTTPS) | When you test the connection, collect data or apply a change |
| github.com (HTTPS) | Only when you press the update button. APO downloads public files and does not upload your configuration |
| choiceguidelab.com | Only when you press the purchase button. It opens in your browser |

APO sends no usage statistics. License keys are checked offline. On a closed network, load files by hand and copy the `updates` folder from another PC.

**FortiGate permissions.** None are needed if you upload files. For the API, create a separate REST API administrator, limit Trusted Hosts to your PC, and delete it when you finish.

| Task | Permission |
| --- | --- |
| Collect the configuration | Administrator Users and Maintenance: Read/Write. Everything else: Read. CLI Execute: on. If this is too wide, upload a backup file instead |
| Disable policies, change address objects | Firewall: Read/Write. Everything else: Read. Execute: off |

APO writes to a device only for these two tasks, only after you confirm, and only with a license. TLS certificate checking is on by default. With checking on, the FortiGate needs a certificate from a public certificate authority. If you turn it off for a self-signed certificate, APO shows the certificate fingerprint and sends the API token only after you confirm it. APO remembers your answer for that device and its newer backups, and asks again if the certificate changes. If you manage several organizations, assign each device to its customer so that APO can tell devices with the same name apart.

**How to check that the file is genuine**
1. Download `APO.exe` and `SHA256SUMS.txt` from https://github.com/choiceguidelab/apo-public/releases/latest
2. In PowerShell, run `Get-FileHash .\APO.exe -Algorithm SHA256`
3. Compare the result with the value in `SHA256SUMS.txt`. Do not run the file if they differ.

APO.exe does not carry a Windows code signature, so Windows may show an "unknown publisher" message. Updates installed from inside APO are checked against an RSA-3072 signature and a SHA-256 value before they start.

**Contact:** choiceguidelab@gmail.com
