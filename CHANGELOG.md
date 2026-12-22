# Changelog

Versions follow [SemVer](https://semver.org/).

## 0.2.2

### Changed
- Compatible with DeepSeek Harness `0.3.0-rc.4` (`engines.dsh: ^0.3.0-rc.4`).
- The settings route and browser event stream now use WebServer `auth: 'required'`. WebServer and Connection enforce browser admission; the removed `Connection.requestRejection` fence is no longer called.
