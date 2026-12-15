# Storage, devices and people

Three things you set in Settings after setup: where recordings are saved, the
address the apps use, and who can sign in. They work the same on Windows, Mac,
Linux, Docker and Unraid.

## Where recordings are saved

Open **Settings, Recording, Storage**.

- **Recordings folder.** New recordings are saved here. The page shows how
  much room is left on that disk. It warns you when less than 50 GB is free.
  A long game in HD takes about 20 GB.
- **Browse.** Opens a list of folders on the server. Click a folder to go
  into it, then press **Use this folder**, then **Save**.
- **Use the standard folder.** Puts new recordings back in the install's
  own folder.

When you change the folder, recordings you already have stay where they are.
They still play, and CouchElephant still deletes them by your keep rules. Only
new recordings go to the new folder.

The standard folders:

| Install | Standard recordings folder |
| --- | --- |
| Windows | `C:\ProgramData\CouchElephant\recordings` |
| Mac | `~/Library/Application Support/CouchElephant/recordings` |
| Linux package | `/var/lib/couchelephant/recordings` |
| Docker and Unraid | `/recordings` (the folder you mount) |

On Windows, the standard folder is on drive C:. If drive C: is small, pick a
folder on a bigger drive, such as `D:\Recordings`.

### Docker and Unraid

CouchElephant can only save to disks that you mount into the container. A
folder on the container's own disk is lost when the container is updated, so
Settings refuses it. To use another disk, mount it first (for example
`-v /mnt/bigdisk/tv:/bigdisk`), then pick `/bigdisk` in **Storage**.

### Library folder

With no Plex, or for recordings Plex does not take, finished recordings are
filed in the **Library folder**. It is on the same **Storage** tab. A name,
such as `library`, puts it inside the recordings folder. A whole path, such as
`D:\TV Library`, puts it anywhere. See
[[Set up without Plex|Set-up-without-Plex]].

## The address the apps use

Open **Settings, Devices and remote access, Devices**. The QR code and the
address under it are what the iPhone, iPad and Apple TV apps use to connect.

CouchElephant finds this address by itself. If the address is wrong (most
often in Docker on the default bridge network), type the right one in
**Address the apps use** and press **Save**. Use this computer's address on
your home network, such as `192.168.1.20` or `192.168.1.20:8710`. The QR code
changes at once. Leave the box empty to go back to the address CouchElephant
finds.

## People

Open **Settings, Devices and remote access, People**. The list shows every
account on this server.

To add a person, fill in **Add a person**:

- **Username** and **Password** (at least 8 characters).
- **Can do:**
  - **Watch and record (cannot change Settings).** The person can watch,
    record and make rules. They can look at Settings but not change them.
  - **Everything, Settings too (administrator).** Full control.

Press **Add**. The person shows in the list at once.

The accounts are used when sign-in is on (**Remote access, Sign-in, Local
accounts**) and when people connect from away from home. See
[[Reverse proxy and remote access|Reverse-proxy-and-remote-access]].

To remove a person, press **Remove** on their row. You cannot remove your own
account.
