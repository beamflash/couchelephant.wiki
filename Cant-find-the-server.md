<!-- Pictures: run `./scripts/quickstart_apple_shots.sh` and
     `./scripts/test.sh --quickstart` in the main repository.
     See docs/DEVELOPING.md, "Remaking the Quick Start pictures in the wiki". -->
# Can't find the server?

The apps find CouchElephant by itself when both are on the same home network.
The server announces itself with Bonjour (also called mDNS). If the app's list
stays empty, one of the things below is in the way. You can always type the
address instead.

![Nothing found, with help to type the address](images/qs-iphone-04-nothing-found.png)

## Type the address

1. Open CouchElephant in a browser. The setup page shows the address at the
    bottom. After setup, it is in **Settings, Devices and remote access, Devices**, under
    the QR code.

    ![The address under the QR code](images/qs-server-10-qr.png)

2. Type that address in the app, for example `192.168.1.20:8710`. Press
    **Connect**.

On an iPhone or iPad you can also scan that QR code with the camera.

If the address changes later, a paired app finds the server again by itself.

## Docker's bridge network

On Docker's default bridge network, the container cannot announce itself on
your home network. You have two choices:

- Use host networking: `--network host` in `docker run`, or
  `network_mode: host` in `docker-compose.yml`. On Unraid, set **Network Type**
  to **Host**. This is the default in the repository's `docker-compose.yml`.
- Stay on the bridge and type the address in the app. In **Settings, Devices
  and remote access, Devices**, type the computer's address in **Address the
  apps use**, for example `192.168.1.20`. (Or start the container with
  `-e COUCHELEPHANT_ADDRESS=192.168.1.20`.) The setup page and the QR code then
  show the right address.

## VLANs and separate networks

Bonjour does not cross from one network segment (VLAN) to another. A guest
Wi-Fi network is often a separate segment too. If the Apple TV or phone is on
one segment and the server on another:

- Turn on an mDNS reflector (also called an mDNS repeater or Bonjour gateway)
  on your router. Most routers that support VLANs have one. Let it repeat
  between the two segments.
- Allow port 8710 from the apps' segment to the server.
- Or skip the reflector and type the address.

## The app was not allowed to look

On an iPhone or iPad, open **Settings, Privacy & Security, Local Network**.
Turn on **CouchElephant**. Then open the app again.

## The server does not announce itself

In CouchElephant, open **Settings, Devices and remote access, Devices**. Check that **Let apps find this server on your network** is on.

See also [[Troubleshooting]].
