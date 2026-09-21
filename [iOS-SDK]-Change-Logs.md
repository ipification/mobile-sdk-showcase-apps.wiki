## Version History

### Version 2.2.1 - Sep 25, 2026
- Added `MultiAuthCallback.onSMSSuccess` and `verifySMSOTP(otpCode:authReqId:nonce:)` so the SMS OTP result is delivered on the same callback after an IP → SMS fallback.
- `IPificationTheme` and `IPificationLocale` values can now be set individually.
- Error reports now send `state` as a separate field and always include `login_hint`.
- Added `app-package`, `app-version` and `app-build` headers (host app bundle id, version and build).
- Fixed SMS verification lock not being released after a successful OTP request; a second SMS request can now be started without calling `reset()`. 

### Version 2.2.0 - Jun 22 2026
- Release with open source

### Version 2.1.14 - May 18 2026
- Improve File Size

### Version 2.1.12 - May 13 2026
- Fixed compile issue.

### Version 2.1.11 - May 12 2026
- Added SMS capability.


### Version 2.1.10 - Jan 20 2026
- Fixed URL-encoding issue.

### Version 2.1.9 - Sept 03 2025
- Fixed state issue
- Removed deprecated header

### Version 2.1.8 - Jun 09 2025
- Disable validation when the client uses request parameters

### Version 2.1.7 - Jun 05 2025
- Support base URL for custom-region servers

### Version 2.1.6 - April 09 2025
- Disable validation when using a custom URL

### Version 2.1.5 - Feb 28 2025
- Fixed incorrect private ip isssue

### Version 2.1.4 - Feb 20 2025
- Correct the version (3)

### Version 2.1.3.1 - Dec 20 2024
- Built in Xcode 16 with Bitcode disabled

### Version 2.1.3 - Dec 19 2024
- Enabled auto-generated state parameter.
- Updated SIM information in headers following the deprecation of Carrier functionality

### Version 2.1.2 - Oct 25 2024
- Disabled auto-generated state parameter.
- Changed the STAGE domain.
- Enabled retrieval of private IP.

### Version 2.1.1 - Jul 26, 2024
- Bug fixed #27 (The SDK reads the wrong CLIENT_ID if client projects are using the same KEY in info.plist, even though it has been deprecated since 2.0).

### Version 2.1.0 - Jul 08, 2024
- Removed third-party support for forcing cellular connections on iOS versions below 12.
- Updated the Consent ID variable.
- Changed the default setting for sending error reports to true.(#25)
- Updated the function names `checkCoverage` and `startAuthorization` to `startCheckCoverage` and `startAuthentication` (synchronized with Android). (#24)
- Set default scope to PNV scope.(#26)
- Updated the errorCode list (document).

### Version 2.0.11 - May 25, 2023
- Updated IM: Automode.
- Fixed issue #21.

### Version 2.0.10 - Nov 18, 2022
- Improved error logs.
- Added settings to enable/disable sending logs.

### Version 2.0.9 - Nov 9, 2022
- Implemented error log to server.

### Version 2.0.8 - 2022-08-17
- Improved ENV variable.

### Version 2.0.7 - 2022-08-04
- Fixed bug with wrong data packet.

### Version 2.0.6 - 2022-04-27
- Updated IM flows.
- Fixed bug causing crash from header.

### Version 2.0.5 - 2022-04-20
- Updated IM flows.

### Version 2.0.4 - 2022-04-11
- Updated IM flows.

### Version 2.0.3 - 2022-04-15
- Updated IM flows.

### Version 2.0.2 - 2022-04-12
- Updated IM flows.

### Version 2.0.1 - 2022-04-11
- Updated IM flows.

### Version 2.0 - 2022-02-21
- Added IM flows.

### Version 1.8 - 2021-11-12
- Added device headers.
- Bug fix: Crash issue on no-sim card phone.

### Version 1.7 - 2021-10-07
- Supports cookies.
- Trimmed spaces in `login_hint` and `phone` parameters.

### Version 1.6.3 - 2021-09-30
- Bug fix: Duplicated error message.

### Version 1.6.2 - 2021-09-21
- Supports `phone` query param in Coverage API.

### Version 1.6.1 - 2021-09-15
- Supports `operator_code` in Coverage API.

### Version 1.6 - 2021-09-03
- Implemented connection via network framework for iOS 12+.
- Supports `mnc` & `mcc` in the request parameter.

### Version 1.5 - 2021-05-17
- Updated redirect checking function.
- Added `send_device_info` function.

### Version 1.4 - 2021-04-09
- Supports external redirect URLs.
- Added `setState` function.

### Version 1.3 - 2021-01-28
- Introduced `mobile_id` field in JWT response.
- Added new image describing MobileID.
- Added `state` param in initial request as an example.
- Removed section 'Add a Run Script to remove unused architectures (distribution)' (deprecated).
- Rebuilt the framework as an XCFramework to support Xcode 12.3 ([reference](https://developer.apple.com/forums/thread/669411)).
- Bug fixes: VoLTE.

### Version 1.2 - 2020-11-13
- Updated Run Script for distribution (Page 8).
- Rebuilt with Xcode 12.2 (iOS 14.2).

### Version 1.1 - 2020-10-02
- Updated handling redirect flow.
- Rebuilt with Xcode 12.0.1 (iOS 14).
