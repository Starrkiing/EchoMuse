# Contributing to EchoMuse

Thank you for contributing. This repository publishes only sanitized technical documentation and utilities. Contributions that do not meet the standards below will be rejected.

## Evidence requirements

- Label every technical result with exactly one evidence tier: **simulation**, **hardware observation**, or **confirmed device functionality**. Definitions are in the [README](README.md#evidence-tiers).
- Never represent an attempted procedure as successful without reproducible evidence.
- Label failures and unverified attempts clearly. A failed or incomplete experiment is useful; a mislabeled success is not.
- Confirmed device functionality requires a reproducible description and evidence from authorized, personally owned hardware.
- Device modification procedures must not be published until they have undergone separate review. Do not include them in pull requests.

## Placeholders

Replace environment-specific values with generic placeholders. Do not commit live or historical values "for context."

| Kind | Placeholder |
| --- | --- |
| IPv4 or IPv6 address | `<DEVICE_IP>` |
| MAC address | `<DEVICE_MAC>` |
| Device serial number | `<DEVICE_SERIAL>` |
| Wireless network name | `<SSID>` |
| Account, email, or username | `<ACCOUNT>` |
| Personal filesystem path | `<HOME_PATH>` |
| Hostname | `<DEVICE_HOST>` |
| Tunnel or ingress URL | `<TUNNEL_URL>` |
| API key, token, or password | `<SECRET>` |

If you need a numeric IPv4 example in documentation, use only IANA documentation ranges:

- `192.0.2.0/24` (TEST-NET-1)
- `198.51.100.0/24` (TEST-NET-2)
- `203.0.113.0/24` (TEST-NET-3)

Do not use addresses from a real LAN, public space, or link-local range as examples. Do not use real MAC addresses, even as "samples."

## Security gates

Complete all five gates before every public commit:

1. **Secret scan.** Run the repository secret scanner (locally with Gitleaks or the CI workflow) and resolve any findings before pushing.
2. **Inspect content.** Review documentation, scripts, screenshots, and logs for credentials, personal data, network identifiers, serial numbers, and other sensitive information.
3. **Replace environment-specific values.** Use the placeholders above. No live IPs, MAC addresses, tunnel URLs, or home-directory paths.
4. **No imported private history.** Do not import commits, branches, or files from private repositories, and do not copy proprietary or unpublished material. New contributions must have a clean history.
5. **Redistribution authorization.** Confirm that every added file is authorized for public redistribution. Amazon firmware binaries and other copyrighted third-party materials must not be committed.

Pull requests should fill out `.github/pull_request_template.md`, which repeats this checklist.

## What not to contribute

- Credentials, passwords, API keys, tokens, or certificates.
- Public or private IP addresses (except the documentation ranges above), MAC addresses, tunnel URLs, or device serial numbers.
- Personal account information, network configurations that identify a real network, or filesystem paths that contain personal information.
- Amazon proprietary firmware images or other copyrighted material without redistribution authorization.
- Device modification or unlock procedures that have not received separate review.
- Functional exploit or unlock tooling.

## Repository checks

A GitHub Actions workflow runs Gitleaks and a custom pattern scan on every push and pull request. The custom scan fails on IPv4 addresses outside documentation ranges, MAC addresses, common tunnel URL hosts, private-key block headers, and firmware image file extensions. Do not weaken these checks to make a contribution pass. Fix the content instead.

Optional local setup: if you use [pre-commit](https://pre-commit.com/), run `pre-commit install` so Gitleaks and the pattern scan run before you commit.
