[core](../../index.md) / [at.specure.config](../index.md) / [Config](./index.md)

# Config

`interface Config`

An interface that contains all config values need by core module and other modules that depends of it

### Properties

| Name | Summary |
|---|---|
| [canManageLocationSettings](can-manage-location-settings.md) | User can menage location settings from the settings menu by opening application or system settings`abstract var canManageLocationSettings: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [controlServerCheckPrivateIPv4Host](control-server-check-private-i-pv4-host.md) | Url to the host for IPv4 test, example "v4.myhost.com"`abstract var controlServerCheckPrivateIPv4Host: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [controlServerCheckPrivateIPv6Host](control-server-check-private-i-pv6-host.md) | Url to the host for IPv6 test, example "v6.myhost.com"`abstract var controlServerCheckPrivateIPv6Host: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [controlServerCheckPublicIPv4Url](control-server-check-public-i-pv4-url.md) | Link to check public IPv4 address, example "v4.myhost.com/ControlServer/V2/ip`abstract var controlServerCheckPublicIPv4Url: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [controlServerCheckPublicIPv6Url](control-server-check-public-i-pv6-url.md) | Link to check public IPv6 address, example "v6.myhost.com/ControlServer/V2/ip`abstract var controlServerCheckPublicIPv6Url: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [controlServerHost](control-server-host.md) | Control server host, example "myhost.com"`abstract var controlServerHost: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [controlServerPort](control-server-port.md) | Port that should be used for control server client`abstract var controlServerPort: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [controlServerRequestTestPath](control-server-request-test-path.md) | end of the url for getting new test settings from the control server, example "ControlServer/testRequest"`abstract var controlServerRequestTestPath: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [controlServerSettingsPath](control-server-settings-path.md) | End of the url for getting settings from the control server, example "ControlServer/settings"`abstract var controlServerSettingsPath: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [controlServerUseSSL](control-server-use-s-s-l.md) | Allows to use "https://" when enabled otherwise "http://" should be used`abstract var controlServerUseSSL: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [expertModeEnabled](expert-mode-enabled.md) | Shows an expert menu to the user if enabled in settings screen`abstract var expertModeEnabled: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [expertModeUseIpV4Only](expert-mode-use-ip-v4-only.md) | Allows to use IPv4 protocol for requests`abstract var expertModeUseIpV4Only: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [loopModeDistanceMeters](loop-mode-distance-meters.md) | Distance triggering in loop mode while [loopModeEnabled](loop-mode-enabled.md) in meters`abstract var loopModeDistanceMeters: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [loopModeEnabled](loop-mode-enabled.md) | Loop mode is enabled`abstract var loopModeEnabled: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [loopModeWaitingTimeMin](loop-mode-waiting-time-min.md) | Time waiting while loop mode is enabled [loopModeEnabled](loop-mode-enabled.md) in minutes`abstract var loopModeWaitingTimeMin: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [NDTEnabled](-n-d-t-enabled.md) | Shows that NDT is enabled`abstract var NDTEnabled: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [skipQoSTests](skip-qo-s-tests.md) | Show that QoS tests can be skipped`abstract var skipQoSTests: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
