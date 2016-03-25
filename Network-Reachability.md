react-native-background-geolocation uses the [Reachability](https://github.com/tonymillion/Reachability) component by tonymillion to detect network-status changes.

### iOS Network Reachability Flags
| Status | Flag |
|---|---|
| Is WWAN | **`W`** |
| Reachable | **`R`** |
| Connection required | **`c`** |
| Transient connection | **`t`** |
| Intervention required | **`i`** |
| Connection on-traffic | **`C`** |
| Connection on-demand | **`C`** |
| Is local address | **`l`** |
| Is direct | **`d`** |

### Example log messages.
You can observe these messages by changing connection-status on your iOS device (with your app running in background with aggressive-monitoring engaged (ie: `changePace(true)` or `preventSuspend: true`)

- Toggle **Airplane Mode**
- Toggle **Cellular Data**
- Toggle **WiFi**

```
╔═════════════════════════════════════════════════
║TSLocationManager ► Network: No Connection
╠═════════════════════════════════════════════════
╟─ Flags: -- -------
.
.
.
╔═════════════════════════════════════════════════
║TSLocationManager ► Network: Cellular
╠═════════════════════════════════════════════════
╟─ Flags: WR -t-----
.
.
.
╔═════════════════════════════════════════════════
║TSLocationManager ► Network: WiFi
╠═════════════════════════════════════════════════
╟─ Flags: -R -------
.
.
.
```