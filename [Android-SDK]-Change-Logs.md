# Version History
## Version 2.2.9 - Oct 06, 2026
- IP channel requests include a `rooted` header (`yes`/`no`). Detection is best-effort, for diagnostics only, and does not block authentication.
- Requests header include an `error-report` header (`on`/`off`) reflecting `sendErrorReportsEnabled`.
- `IPificationError` exposes the `state` captured when the error was created, when one is available.

### Changed
- Error reports use the `state` captured with the error, so a newer request no longer overwrites it. It is also sent as a separate `state` field.
- Device diagnostics now include root status, host app information and error-reporting status.
- **Privacy note:** device diagnostics now show the full input phone number (previously only the last 4 digits). This affects `IPConfiguration.generateDeviceInfo()` and the TS.43 debug log (`debug = true`). Keep `debug` off in production and handle this output as personal data.


## Version 2.2.8 - Sep 14, 2026
- Custom parameters and headers can be scoped per authentication channel (IP / TS43 / SMS) via `AuthRequest.Builder`.
- Improved redirect handling: the callback URI is matched by scheme, host and path.
- Roll back to the default network when Wi-Fi is turned off.

## Version 2.2.7 - Sep 8, 2026
- Force the cellular network even when Wi-Fi is off.

## Version 2.2.6 - Aug 26, 2026
- Use the default cellular network when Wi-Fi is disconnected.
- Removed the cellular IP from the device diagnostic logs.

## Version 2.2.5 - Jul 16, 2026
- Release the forced cellular binding before the TS43 / SMS fallback flows.
- Improved the VPN failure case: fail fast when a VPN blocks cellular binding and report a VPN-specific error.

## Version 2.2.4 - Jul 16, 2026
- Avoid debug metric overhead when SDK debug is disabled.
- Documentation update.

## Version 2.2.3 - Jun 24, 2026
- Fixed the wrong `login_hint` value.

## Version 2.2.2 - Jun 22, 2026
- Improved the DNS retry.

## Version 2.2.1 - Jun 19, 2026
- Documentation fixes for the open-source release.

## Version 2.2.0 - Jun 15, 2026
- Initial public (open source) release.

## Version 2.1.15 - May 12, 2026
- Introduced TS43 support.
- Added SMS capability.
- Requires Kotlin 2.2.21

## Version 2.1.12 - Nov 17, 2025
- Add a feature that allows forcing cellular connectivity across the whole app.
- Add a function that supports obtaining the phone number using TelephonyManager.

## Version 2.1.11.1 - Oct 27, 2025
- Allow to update the log's endpoint

## Version 2.1.11 - Sep 9, 2025
- Improve network process
- Improve the dual SIM information in request header

## Version 2.1.10 - Jul 16, 2025
- Improve network process
- Added retry mechanism for forcing cellular network and HTTP requests to improve conversion

## Version 2.1.9.3 - Jun 11, 2025
- Fix issue no state when user not use setState function

## Version 2.1.9.2 - Jun 6, 2025
- Disable validation when the client uses request parameters

## Version 2.1.9.1 - Jun 5, 2025
- Improve network process

## Version 2.1.9 - May 21, 2025
- Changed boolean variable to `AtomicBoolean`
- Configured `BASE_URL` for new regional server (ID)

## Version 2.1.8.1 - Apr 28, 2025
- Remove user-agent of telco requests (#44)
- Add new domain config for Sri Lanka - ideabiz.lk

## Version 2.1.8 - Apr 14, 2025
- Expose the timeout constant of requesting network 

## Version 2.1.7 - Mar 21, 2025
- Updated the whitelist for ARG

## Version 2.1.6.1 - Jan 24, 2025
- Bug Fixed for IM

## Version 2.1.6 - Jan 18, 2025
- Bug Fixed for setState()

## Version 2.1.5 - Nov 26, 2024
- Updated the whitelist for Smartfren.

## Version 2.1.4.1 - Oct 27, 2024
- Fixed IM Bug.
- Updated the header key for private IP.

## Version 2.1.4 - Oct 22, 2024
- Disabled auto-generated state parameter.
- Changed the STAGE domain.
- Added whitelist domain configuration for the UK.
- Enabled retrieval of private IP.

## Version 2.1.3 - Jul 8, 2024
- Bug Fixed #40 (issued on 1010-HK), #42 (empty scope).
- Changed default to TRUE for auto submission of error reports to the IP server. (`IPConfiguration.getInstance().sendErrorReportsEnabled = true/false`).

## Version 2.0.14.1 - Jun 5, 2024
- Maintenance release on the 2.0.x line.
- Added check to prevent secondary callback.
- Disabled `retryOnConnectionFailure` of OkHttp3.

## Version 2.1.2 - Apr 17, 2024
- Added Canada Telco TELUS.
- Changed state length to 16 and formatted it with prefix: `ip-sdk-`.

## Version 2.1.1 - Feb 24, 2024
- Removed adding `android:networkSecurityConfig="@xml/ipification_network_security_config"` by default.
- Added ATS Thailand.

## Version 2.1.0 - Nov 13, 2023
- Updated the SDK project to be compatible with JDK 17, as Jenkins has already been upgraded to version 17.
- Changed the constant header from `wifi-on` to `wifi` for consistency (previously, it was `wifi-on`).
- Disabled retry connections for redirect URLs to reduce user waiting time.
- Split the IP and IM classes and callback to avoid confusing the client.
- Improvement: Limit the request per device per launch app (#35).
- Disabled required validation for scope by default (#37).

## Version 2.0.17 - May 19, 2023
- Changed the default ENV to PRODUCTION (previously it was SANDBOX by default).
- Fixed the bug that incorrectly detects MCC MNC (#28).
- Updated MCC MNC 1 | 2 in the header to the slot number (#26).
- Disabled auto submission of errors to the IP server (clients can decide whether to enable it or not) (`IPConfiguration.getInstance().sendErrorLog = true/false`).
- Updated the whitelist URLs for HTTP requests in the ID market. Now users can specify the URLs they want to bypass if they consider `cleartextTrafficPermitted = true` to be too risky (#31).
- Added a check in the unregisterNetwork function for the Samsung brand only (the only brand we found that shows the 3G indicator). This will limit the risk if the client does not correctly implement the unregisterNetwork function (#32).

## Version 2.0.16 - Nov 1, 2022
- Added auto submission of errors to the IP server - OKhttp3.x.

## Version 2.0.15 - Nov 1, 2022
- Added auto submission of errors to the IP server.

## Version 2.0.14 - Aug 24, 2022
- Added session params.

## Version 2.0.13 - Aug 24, 2022
- Added session params - OKhttp3.x.

## Version 2.0.12 - Jun 13, 2022
- Improved ENV variable.

## Version 2.0.11 - Jun 13, 2022
- Improved ENV variable - OKhttp3.x.

## Version 2.0.10 - Jun 13, 2022
- Updated IM flow (exposed API).

## Version 2.0.9 - Jun 11, 2022
- Updated IM flow (automode) - OKhttp3.x.

## Version 2.0.8 - Jun 10, 2022
- Updated IM flow (automode).

## Version 2.0.7 - Jun 6, 2022
- Updated IM flow (automode) - OKhttp3.x.

## Version 2.0.6 - Apr 27, 2022
- Updated IM flow (automode).
- Fixed bug.

## Version 2.0.5 - Apr 27, 2022
- Updated IM flow (automode) - OKhttp3.x.

## Version 2.0.4 - Apr 17, 2022
- Updated IM flow.

## Version 2.0.3 - Apr 9, 2022
- Updated IM flow - OKhttp3.x.

## Version 2.0.2 - Apr 8, 2022
- Updated IM flow.

## Version 2.0.1 - Mar 3, 2022
- Implemented IM flow.

## Version 2.0 - Mar 3, 2022
- Implemented IM flow.

## Version 1.8 - Nov 12, 2021
- Implemented issue #12.
- Disabled logs.
- Added device headers.

## Version 1.7 - Oct 7, 2021
- Supports cookies.
- Trimmed spaces in `login_hint` and `phone` parameters.

## Version 1.6.3 - Sep 28, 2021
- Updated new function to get Active Data.

## Version 1.6.2 - Sep 21, 2021
- Supports phone query param in Coverage API.

## Version 1.6.1 - Sep 15, 2021
- Supports `operator_code` in Coverage API.

## Version 1.6 - Sep 3, 2021
- Supports `mnc` & `mcc` in the request parameter.

## Version 1.5 - May 17, 2021
- Updated redirect checking function.
- Added headers function.

## Version 1.4 - Apr 9, 2021
- Supports external redirect URLs.
- Added `setState` function.

## Version 1.3 - Dec 22, 2020
- Introduced `mobile_id` field in JWT response.
- Added new image describing MobileID.
- Added `state` param in initial request as an example.
- Bug Fixes: Not hiding 4G icon after using IPification API on SS devices.
- Added functions in response to get exact values (`isAvailable()`, `getCode()`), removed `registerCallback` method.

## Version 1.2 - Dec 2, 2020
- Added function to get configuration values.
