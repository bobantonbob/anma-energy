![ANMA Energy by ANMA Electric](assets/anma.svg)

[Open the platform](https://app.anma-electric.com.ua/) · [Download Android APK 0.42.0](https://github.com/bobantonbob/anma-energy/releases/download/v0.42.0/ANMA-Energy-0.42.0-56.apk) · [Release notes](https://github.com/bobantonbob/anma-energy/releases) · [Discussions](https://github.com/bobantonbob/anma-energy/discussions)

**ANMA Energy** helps solar installers, engineers and system owners compare equipment, plan a system and monitor supported inverters. ANMA Electric develops the platform in Ukraine.

**Test on iPhone** · [iOS 0.3.7 preview](https://github.com/bobantonbob/anma-energy/releases/tag/ios-v0.3.7) · [Installation guide](docs/ios.md) · [Screenshots](#ios-preview)

## Mobile web preview

| Equipment library | 3D gallery | Dashboard templates |
| :---: | :---: | :---: |
| [![Equipment library](assets/web-0.png)](assets/web-0.png) | [![3D gallery](assets/web-2.png)](assets/web-2.png) | [![Dashboard templates](assets/web-4.png)](assets/web-4.png) |

[View Android screenshots](#android-preview) · Select any screenshot to enlarge it.

This is the official public home for user guides, release notes, compatibility reports and feedback. The application source code and equipment database are private.

## Start with a model number

Suppose you have a quote for a hybrid inverter and want to know which battery to pair with it.

1. Find the exact model in the [equipment library](https://app.anma-electric.com.ua/). Check its region and suffix. Open the manufacturer's datasheet or the archived copy where available.
2. Use [Compare](https://app.anma-electric.com.ua/compare/) to put **two to four products from one category** side by side. Check the battery voltage range and charging current. A blank value means the specification is missing.
3. Open [System Builder](https://app.anma-electric.com.ua/designer/) to explore a proposed configuration. Confirm compatibility against the installation manuals for the exact inverter, battery and BMS.
4. Before a site visit, save the product specifications on Android. Open them once in airplane mode to check what is available offline.

## Explore the platform

| Tool | What you can do |
| --- | --- |
| [Equipment library](https://app.anma-electric.com.ua/) | Search by brand or model. Browse inverters, batteries, PV modules, microinverters, smart meters and EV chargers. |
| [3D equipment](https://app.anma-electric.com.ua/equipment-3d/) | Rotate selected devices, open available covers and select labels to explore ports and components. These educational reconstructions can differ from a particular hardware revision. |
| [Dashboards](https://app.anma-electric.com.ua/dashboards/) | Browse Home Assistant dashboard designs on your phone and continue setup on a computer. |
| [ANMA Connect](docs/connect.md) | Read supported inverter data over a local network and report which measurements work on your installation. |

## Platforms

| Platform | Availability |
| --- | --- |
| **Android** | [Signed APK 0.42.0](https://github.com/bobantonbob/anma-energy/releases/download/v0.42.0/ANMA-Energy-0.42.0-56.apk) · No sign-in required to download · [Installation and offline guide](docs/android.md) |
| **Web** | [Open in a browser](https://app.anma-electric.com.ua/) on desktop or mobile. Some features depend on your account or subscription. |
| **Google Play** | Publication in preparation. No public testing link yet. |
| **iOS** | [Download unsigned IPA 0.3.7](https://github.com/bobantonbob/anma-energy/releases/download/ios-v0.3.7/ANMA-Connect-0.3.7-unsigned.ipa) · iOS 15+ · [Sign on a computer before installing](docs/ios.md) |

## Android preview

Open **Inverter** in ANMA Energy for Android 8.0 or later. ANMA Connect shows solar production, home consumption, battery charging or discharge, and grid import or export on supported systems.

| Power flow | Theme and power scale | Background photo |
| :---: | :---: | :---: |
| [![Solar, grid, battery and home power](assets/android-0.png)](assets/android-0.png) | [![Colors, scale and motion controls](assets/android-1.png)](assets/android-1.png) | [![Background gallery and tint slider](assets/android-3.png)](assets/android-3.png) |

These screenshots show the English panel bundled with APK 0.42.0 using sample readings. Select any image to enlarge it.

[Install or update](docs/android.md) · [Local Wi-Fi](docs/connect.md#local-wi-fi) · [Remote access with Tailscale](docs/connect.md#remote-access-with-tailscale) · [Report a test](docs/connect.md#compatibility-reports)

## iOS preview

Test ANMA Connect on your iPhone over local Wi-Fi. Watch solar, battery, grid and home power, customize the panel and review the power chart for today or the last hour. Choose English, Ukrainian, Russian, German, Spanish, Italian, French or Polish in the top bar.

| Photo background | Dark theme | Service and calibration |
| :---: | :---: | :---: |
| [![Solar and battery flows over a solar farm](assets/ios-solar.png)](assets/ios-solar.png) | [![Dark panel with PV readings](assets/ios-dark.png)](assets/ios-dark.png) | [![Diagnostics, reserve and grid correction](assets/ios-service.png)](assets/ios-service.png) |

English iPhone Simulator screenshots with sample data. Select a screenshot to enlarge it.

**Testing requires a Mac or Windows PC, a USB cable and your own Apple Account.** Opening the unsigned IPA in Safari will not install it. [Install and connect](docs/ios.md) · [Share a test result](docs/ios.md#share-a-test-result)

## Help improve ANMA Energy

- [Report a bug](https://github.com/bobantonbob/anma-energy/issues/new?template=bug.yml) with the version and steps to reproduce it.
- [Request device support](https://github.com/bobantonbob/anma-energy/issues/new?template=device.yml) with the exact model and a public manufacturer reference.
- [Start a discussion](https://github.com/bobantonbob/anma-energy/discussions) about workflows, features or testing.

**GitHub posts are public.** Keep serial numbers, account details, network addresses, QR codes and private logs out of posts. For account issues or security concerns, contact [ANMA Electric privately](mailto:anma.electric@gmail.com).

## Roadmap

Current priorities are Android and iOS testing, broader inverter compatibility and more interactive equipment guides.

[Privacy](https://app.anma-electric.com.ua/legal/privacy/) · [Data and sources](https://app.anma-electric.com.ua/legal/data-sources/) · [ANMA Electric](https://anma-electric.com.ua/)

© ANMA Electric. All rights reserved. Product names and trademarks belong to their respective owners.
