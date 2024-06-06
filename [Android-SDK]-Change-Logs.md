
## Version History

### Version 2.1.2 - 2024-04-17
- Added Canada Telco TELUS.
- Changed state length to 16 and formatted it with prefix: `ip-sdk-`.

### Version 2.1.1 - 2024-02-24
- Removed adding `android:networkSecurityConfig="@xml/ipification_network_security_config"` by default.
- Added ATS Thailand.

### Version 2.1.0 - 2023-11-13
- Updated the SDK project to be compatible with JDK 17, as Jenkins has already been upgraded to version 17.
- Changed the constant header from `wifi-on` to `wifi` for consistency (previously, it was `wifi-on`).
- Disabled retry connections for redirect URLs to reduce user waiting time.
- Split the IP and IM classes and callback to avoid confusing the client.
- Improvement: Limit the request per device per launch app (#35).
- Disabled required validation for scope by default (#37).

### Version 2.0.17 - 2023-05-19
- Changed the default ENV to PRODUCTION (previously it was SANDBOX by default).
- Fixed the bug that incorrectly detects MCC MNC (#28).
- Updated MCC MNC 1 | 2 in the header to the slot number (#26).
- Disabled auto submission of errors to the IP server (clients can decide whether to enable it or not) (`IPConfiguration.getInstance().sendErrorLog=true/false`).
- Updated the whitelist URLs for HTTP requests in the ID market. Now users can specify the URLs they want to bypass if they consider `cleartextTrafficPermitted=true` to be too risky (#31).
- Added a check in the `unregisterNetwork` function for the Samsung brand only (the only brand we found that shows the 3G indicator). This will limit the risk if the client does not correctly implement the `unregisterNetwork` function (#32).

### Version 2.0.16 - 2022-11-01
- Added auto submission of errors to the IP server.

### Version 2.0.15 - 2022-11-01
- Added auto submission of errors to the IP server.

### Version 2.0.14.1 - 2024-06-05
- Added check to prevent secondary callback
- Disabled retryfailure of OKHTTP3

### Version 2.0.14 - 2022-08-24
- Added session params.

### Version 2.0.13 - 2022-08-24
- Added session params - OKhttp3.x.

### Version 2.0.12 - 2022-06-13
- Improved ENV variable.

### Version 2.0.11 - 2022-06-13
- Improved ENV variable - OKhttp3.x.

### Version 2.0.10 - 2022-06-13
- Updated IM flow (exposed API).

### Version 2.0.9 - 2022-06-11
- Updated IM flow (automode) - OKhttp3.x.

### Version 2.0.8 - 2022-06-10
- Updated IM flow (automode).

### Version 2.0.7 - 2022-06-06
- Updated IM flow (automode) - OKhttp3.x.

### Version 2.0.6 - 2022-04-27
- Updated IM flow (automode).
- Fixed bug.

### Version 2.0.5 - 2022-04-27
- Updated IM flow (automode) - OKhttp3.x.

### Version 2.0.4 - 2022-04-17
- Updated IM flow.

### Version 2.0.3 - 2022-04-09
- Updated IM flow - OKhttp3.x.

### Version 2.0.2 - 2022-04-08
- Updated IM flow.

### Version 2.0.1 - 2022-03-03
- Implemented IM flow.

### Version 2.0 - 2022-03-03
- Implemented IM flow.

### Version 1.8 - 2021-11-12
- Implemented [issue #12](https://github.com/bvantagelimited/ipification-android-sdk/issues/12).
- Disabled logs.
- Added device headers.

### Version 1.7 - 2021-10-07
- Supports cookies.
- Trimmed spaces in `login_hint` and `phone` parameters.

### Version 1.6.3 - 2021-09-28
- Updated new function to get Active Data.

### Version 1.6.2 - 2021-09-21
- Supports `phone` query param in Coverage API.

### Version 1.6.1 - 2021-09-15
- Supports `operator_code` in Coverage API.

### Version 1.6 - 2021-09-03
- Supports `mnc` & `mcc` in the request parameter.

### Version 1.5 - 2021-05-17
- Updated redirect checking function.
- Added `headers` function.

### Version 1.4 - 2021-04-09
- Supports external redirect URLs.
- Added `setState` function.

### Version 1.3 - 2020-12-22
- Introduced `mobile_id` field in JWT response.
- Added new image describing MobileID.
- Added `state` param in initial request as an example.
- Bug Fixes: Not hiding 4G icon after using IPification API on SS devices.
- Added functions in response to get exact values (`isAvailable()`, `getCode()`), removed `registerCallback` method.

### Version 1.2 - 2020-12-02
- Added function to get configuration values.
