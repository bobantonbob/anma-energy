# ANMA Connect

[Back to overview](../README.md)

[Install ANMA Energy for Android](android.md) and open **Inverter**. Start on site to verify the logger address and protocol before setting up remote access.

## Local Wi-Fi

1. Join the same network as the logger. Leave **Tailscale · Remote access** off in ANMA Connect.
2. Tap **Find by IP**. If the logger does not appear, find its local IP in the router’s device list and enter it manually.
3. Check the port and device ID for your installation. The table gives starting values.
4. Tap **Connect**. Look for **LIVE** and a timestamp that advances about every five seconds. If SolarMan cannot detect the serial number after 20 seconds, enter the Wi-Fi logger serial printed on its label.

| Connection | Typical TCP port | Settings |
| --- | --- | --- |
| SolarMan V5 | 8899 | Leave Modbus TCP off. Try ID 1 and leave SN blank initially. |
| Direct Modbus TCP | 502 | Enable Modbus TCP and use the configured unit ID. No logger SN is required. |

## Remote access with Tailscale

Keep logger ports off the public internet. Home Assistant is optional.

### On site

1. Choose an always-on router or computer that can reach the logger. Connect it to your Tailscale network and configure it as a [subnet router](https://tailscale.com/docs/features/subnet-routers). Enable IP forwarding on Linux.
2. Advertise just the logger address, for example `192.168.0.100/32`. Replace the example with your logger IP and preserve existing routes.
3. Approve the route for that gateway in the Tailscale admin console. Limit access to authorized devices and the required logger TCP port using your network access policy.

### On the phone

1. Install [Tailscale for Android](https://play.google.com/store/apps/details?id=com.tailscale.ipn), sign in to the same network and connect the VPN.
2. In ANMA Connect enable **Tailscale · Remote access**. Enter the logger’s local IP and the port and ID verified on site. Leave **4via6** blank for a standard route. The gateway’s own Tailscale address belongs to the gateway, not the logger.
3. Tap **Connect**. Test over mobile data with Wi-Fi off. If readings stop, check the gateway, route approval, VPN and access policy.

### Two sites with the same logger IP

Use [4via6](https://tailscale.com/docs/features/subnet-routers/4via6-subnets) for overlapping addresses. Assign a different site ID to each location. Enter the logger IPv4 address and site ID in Connect, tap **Show 4via6 route**, then advertise and approve the resulting /128 on the matching gateway. Keep the same site ID on the phone.

## Check your installation

1. Identify the exact inverter model and logger. The Android reporting flow currently includes Deye LP1 and LP3 drivers and SolarMan V5 and Modbus TCP protocols. Compatibility varies by hardware and firmware.
2. Select the connection settings that match your installation. Keep the logger on the local network.
3. Compare readings with the inverter display at the same time. Check PV generation, battery, grid, load and energy counters separately. A successful connection alone does not confirm every reading.
4. In the app, select the measurements you verified and report whether the connection works, works partially or gives incorrect readings. Describe any missing or implausible values.

## Compatibility reports

Reports submitted in the app go to ANMA Electric for review. A report number confirms receipt. A single installation does not establish support for an entire product family. Public compatibility notes will distinguish verified results from partial support.

For a device that is missing from the app, [request support](https://github.com/bobantonbob/anma-energy/issues/new?template=device.yml). Include a public manual or datasheet if available. Never post credentials, serial numbers or raw diagnostic logs.
