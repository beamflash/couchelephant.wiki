# Connect to Plex

This page is only for people who use Plex's DVR. CouchElephant does not need
Plex. See [[Set up without Plex|Set-up-without-Plex]].

## Sign in with Plex

1. Open CouchElephant. On the setup page (or in **Settings, Channel sources, Plex server**), press
   **Sign in with Plex**.
2. A four-character code shows on the page.
3. Open [plex.tv/link](https://plex.tv/link). Sign in to Plex if it asks. Type
   the code.
4. Go back to CouchElephant. If you have more than one Plex server, pick yours.

Only servers your own account owns are listed. Use the account that runs the
server, not one that someone shared with you.

The code stops working after about 15 minutes. Press the button again for a new
code.

CouchElephant tries each address Plex lists for your server, nearest first. It
keeps the first one that answers and has a DVR. It never keeps a relay address.
If only the relay answers, it tells you, and you can type the address yourself.

## Type the address yourself

If plex.tv cannot be reached, press **Enter it yourself**.

- **Address.** The address must work from inside the container. `127.0.0.1`
  means "this container", not your Plex server. Use the real address of the
  Plex computer, for example `http://192.168.1.10:32400`.
- **Token.** On the Plex server, the token is the `PlexOnlineToken` value in
  `Preferences.xml`. CouchElephant keeps it in its own database and never
  writes it to a log.

On the setup page the button is **Test and save**. In **Settings, Channel sources, Plex server** it is
**Test connection**. Either one tells you which part failed:

| It says | What to do |
| --- | --- |
| No server address set | Type the address. |
| No token set | Paste the token. |
| Could not reach the address | The host or port is wrong, or Plex is off. |
| The server answered but rejected the token | The token is wrong or old. Get a new one. |
| Reached it, but could not read its DVRs | Plex answered but would not list its DVRs. Check the Plex server, then test again. |
| Reached it, but it has no DVR | Add a tuner to Plex first. |

## Pick the server and the DVR

CouchElephant reads the DVR from Plex. If you have no DVR in Plex yet, set up
the tuner and channel lineup in Plex first (Live TV and DVR in Plex). If the
server has more than one DVR, CouchElephant uses the first one Plex lists.

## Time zone

Open **Settings, Guide**. Pick the time zone where the server is. **Use this browser's time zone** fills in yours. Every
time in the app uses it. Changing it never moves a recording.

## Sync

CouchElephant refreshes from Plex every 60 minutes. You can change this in
**Settings, Guide**. Press the sync icon in the header to refresh now.

## Recording folders

This part matters only if CouchElephant DVR is on (see [[Install]]).

Under **Settings, Recording, Plex**, CouchElephant suggests your
TV and Movies folders from your Plex libraries. It checks that it can write to
each one. Nothing is saved until you press **Use these folders**.

If a folder belongs to another computer (for example Plex on a NAS), CouchElephant
tells you why it cannot use it here. Type a folder this computer can reach.

### Folder permissions

When a recording finishes, CouchElephant copies it into your Plex library. Both
apps need write access to the show and season folders:

- If Plex creates a folder as its own user, CouchElephant may not be able to
  write into it, and the copy fails.
- If CouchElephant runs as `root` (or another user) without `PUID` and `PGID`,
  especially on an NFS share with root squash, the copy succeeds but Plex
  cannot delete the recording later (returning `HTTP 400`).

To prevent both problems, run CouchElephant as the same user as Plex. Set
`PUID` and `PGID` to match the user Plex runs as. **Settings, Recording, Plex**
says which user made your library's folders. In Plex, also keep
**Allow media deletion** on under **Settings, Library** if you want to delete
recordings from CouchElephant.

CouchElephant also checks the folders.

- It checks the show and season folders in each library, and again each day.
- When a recording is booked, it checks the folder that recording will use. If
  it cannot write there, it warns you at once, days before the game.
- When the recording starts, it checks again.
- One notice lists each folder it cannot write to. The notice gives the command
  that fixes it, for example:

```bash
chmod -R a+rwX "/path/to/the/folder"
```

On Unraid, the notice points you to the **New Permissions** tool instead.

CouchElephant cannot change the permissions itself. Only the owner of the
folder, or the root user on the NAS, can do that. For NFS, SMB/CIFS, and
mixed-OS share setup, see
[[Network storage and cross-OS setups|Network-storage-and-cross-OS]].

## Read-only access for Plex recordings

If Plex makes your recordings (Mode 1, **Default DVR** set to
**Plex DVR**), CouchElephant can still list and play them in its web pages and apps,
even while Plex is still recording. Mount your Plex TV and Movies library
folders where CouchElephant can read them (read-only is enough). CouchElephant
never writes, renames, moves, deletes or locks files inside a Plex folder. See
[[Plex recordings in CouchElephant|Plex-recordings-in-CouchElephant]].
