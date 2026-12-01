# Security policy

## Authorized research scope

This project is limited to:

- Interoperability research on **authorized, personally owned** Amazon Echo and Echo Show hardware.
- Documentation of hardware characteristics, publicly observable behavior, and compatibility or restriction findings.
- Integration research with Linux, Home Assistant, and alternative voice-assistant software, where that work does not require redistributing proprietary firmware or attacking a service.
- Responsible reporting of vulnerabilities discovered in Amazon products or services through Amazon's official channel, as described below.

## Out of scope

The following are not authorized and must not be documented as project work or contributed to this repository:

- Accessing, bypassing, or attacking devices you do not own or are not authorized to examine.
- Attacks against Amazon accounts, cloud services, authentication, or other people's data or networks.
- Redistributing Amazon proprietary firmware binaries or other copyrighted material without redistribution authorization.
- Publishing credentials, tokens, certificates, personal account information, or live network identifiers.

Device modification procedures are not published here until they have undergone separate review.

## Responsible disclosure to Amazon

If you believe you have found a security vulnerability in an Amazon product or service, including Echo hardware, report it through Amazon's official Vulnerability Research Program:

- Submit a report: <https://hackerone.com/amazonvrp/reports/new>
- Program policy: <https://hackerone.com/amazonvrp>

These URLs are the contact and policy addresses published in Amazon's `security.txt` at <https://www.amazon.com/security.txt>. For vulnerabilities that apply specifically to Amazon Web Services, follow the AWS guidance linked from that file: <https://aws.amazon.com/security/vulnerability-reporting/>.

Do not open a public issue in this repository with exploit details or vulnerability write-ups that have not been disclosed through the official channel.

## Reporting a leak in this repository

If you find credentials, tokens, private keys, personal data, device serial numbers, MAC addresses, tunnel URLs, live IP addresses, firmware binaries, or other restricted material in this repository:

1. **Do not** open a public issue or pull request that quotes the leaked material.
2. Use GitHub's private vulnerability reporting for this repository: open the **Security** tab and choose **Report a vulnerability**, or go to <https://github.com/Starrkiing/EchoMuse/security/advisories/new>.
3. If private reporting is unavailable, contact the repository owner directly without including the secret in a public comment, subject line, or gist.
4. If the leaked value is a live credential, rotate or revoke it at the source.

## Security gates

Before every public commit, contributors must complete the checklist in [CONTRIBUTING.md](CONTRIBUTING.md). Automated secret scanning and pattern checks run on pushes and pull requests. They are a backstop, not a substitute for review.
