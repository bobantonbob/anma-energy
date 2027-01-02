# ANMA Connect for iPhone

[Download unsigned IPA 0.3.7](https://github.com/bobantonbob/anma-energy/releases/download/ios-v0.3.7/ANMA-Connect-0.3.7-unsigned.ipa) · [Release notes](https://github.com/bobantonbob/anma-energy/releases/tag/ios-v0.3.7) · [Overview](../README.md)

**Public test build 10 for iOS 15 or later.** The IPA requires personal signing on a computer. There is no App Store or TestFlight installation for this build.

| Live power flow | Dark theme | Service |
| :---: | :---: | :---: |
| [![Photo background and power readings](../assets/ios-solar.png)](../assets/ios-solar.png) | [![Dark panel and solar inputs](../assets/ios-dark.png)](../assets/ios-dark.png) | [![Diagnostics and battery reserve](../assets/ios-service.png)](../assets/ios-service.png) |

These English screenshots come from the iPhone Simulator with sample readings. Tap any image for a larger view.

## Install or renew

1. On a Mac or Windows PC, download the IPA above and install [Sideloadly](https://sideloadly.io/). Review its Windows prerequisites if applicable. Sideloadly is a third-party signing tool.
2. Unlock your iPhone, connect it by USB and confirm trust only on your own computer.
3. In Sideloadly, select the iPhone under **iDevice**, choose the downloaded IPA and use your own Apple Account to sign it. Select **Start** and wait for **Done**. Never send passwords or verification codes to ANMA.
4. If iOS asks you to trust a developer, check **Settings → General → VPN & Device Management** and verify that the profile belongs to your account. On iOS 16 or later, follow [Apple’s Developer Mode instructions](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device) if prompted.
5. Open the app and allow local network access. Select your language in the top bar.

Free personal signing normally lasts seven days. To renew, repeat the signing process with the same Apple Account and bundle identifier. Keep the app installed to preserve local data.

## Connect to an inverter

1. Join the logger’s Wi-Fi or a local network that can reach it. Open **Inverter → Devices** and tap **Find loggers**. If the list stays empty, enter the logger’s local IP manually.
2. Choose the protocol supported by your equipment. SolarMan V5 typically uses TCP port 8899 and Modbus ID 1. Leave the logger SN blank for automatic detection. If detection times out, enter the serial number from the Wi-Fi logger label. For direct Modbus TCP, check port 502 and the configured unit ID.
3. Tap **Connect inverter**. Compare solar, battery, grid and home readings with the inverter display at the same time. Compatibility varies by model and firmware. This preview targets Deye LP1 and LP3.
4. Open **Flows** and use the gear to adjust the theme, photo transparency and motion. Under **Service**, set the battery reserve or calibrate grid and load readings. These settings do not reprogram the inverter.

Open **Power chart** to switch between today and the last hour. The iPhone estimate covers connected time while the app is open. Gaps are excluded. Inverter energy counters, when supported, are shown separately.

## Share a test result

[Open a public issue](https://github.com/bobantonbob/anma-energy/issues/new?template=bug.yml) for a problem or [start a discussion](https://github.com/bobantonbob/anma-energy/discussions) for a successful test. Include the app and iOS versions, inverter model, firmware, protocol and which readings matched. Describe any disconnects and how to reproduce them.

Omit IP addresses, serial numbers, account information, QR codes and private logs. Check screenshots for identifiers before posting.

## Verify the download

SHA-256 of the unsigned IPA before personal signing

```
6b8a9c4926e664b7105e0fcfc000efff261bb44eda84cfd39d974b2ab7316f03
```
