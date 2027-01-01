# ANMA Energy for Android

[Download APK 0.42.0 from GitHub](https://github.com/bobantonbob/anma-energy/releases/download/v0.42.0/ANMA-Energy-0.42.0-56.apk) · [Download from ANMA Electric](https://app.anma-electric.com.ua/accounts/app/android/) · [Back to overview](../README.md)

## What you can do on Android

On Android 8.0 or later, compare equipment and save specifications for a site visit. Open **Inverter** to monitor a supported installation in ANMA Connect. Home Assistant is optional.

[![Power flow panel with sample readings](../assets/android-0.png)](../assets/android-0.png)

[Connect over Wi-Fi](connect.md#local-wi-fi) · [Connect remotely with Tailscale](connect.md#remote-access-with-tailscale)

## Install or update

1. Use the GitHub APK link above on your phone. The alternative ANMA Electric website download requires sign-in.
2. Download the signed APK. If Android asks, allow installation from that browser only for the installation, then turn the permission back off.
3. Open the APK. For updates, choose **Update** to keep existing app data. If Android reports a signature mismatch, stop and contact support before uninstalling.
4. Sign in with your web account. For Google sign-in, select your account in the system browser and tap **Open ANMA Energy** within two minutes. If the handoff expires, start again from the app.

### Check the download

For version **0.42.0 (56)** the package is `ua.com.anmaelectric.energy`. The SHA-256 digest of the signed APK is

```
d69f2f9714d30b0b78ce9f589981bf73dbf5eeea724854596ef9524404669f3a
```

This digest applies only to that APK. Future builds will have different digests.

## Customize the inverter panel

Tap the gear on the flow panel. Under **Style**, choose a theme, adjust the text size and set the power scale. The scale changes the gauges while the measured values stay the same. Turn **Motion** off for a still diagram.

| Style | Photo |
| :---: | :---: |
| [![Custom palette and power scale](../assets/android-1.png)](../assets/android-1.png) | [![Photo selection and tint](../assets/android-3.png)](../assets/android-3.png) |

Under **Photo**, choose a preset or select **My photo**. Adjust **Tint** until the readings are easy to see. Tap **Done** to return to the panel. These English previews use the panel from APK 0.42.0 and sample data.

## Before going offline

While connected, open a product and save its specifications. Check the saved cards on your phone before leaving coverage. Saving a card stores text specifications. Do not assume the datasheet, 3D viewer or external links will be available offline. Clearing application storage can remove saved cards.

## Testing

Try sign-in, product search, comparison, a 3D model and a saved card offline. For a [bug report](https://github.com/bobantonbob/anma-energy/issues/new?template=bug.yml), include the Android version, app version and the first step that failed. A direct APK installation does not enroll you in Google Play closed testing.
