# filesync

One-way pull of a WebDAV share (e.g. Nextcloud) and a remote directory (rsync over ssh) to local storage, run nightly by cron, with a mail report.

I use it to keep a copy of a club's Nextcloud and of the WordPress backups on its web space on my NAS. Data only flows from the remote side to the local copy: files deleted locally come back with the next run, and the remote side is never changed.

## Quick start

```bash
git clone https://github.com/mrasdev/filesync.git /opt/filesync && cd /opt/filesync && cp config.example config && ${EDITOR:-nano} config
```

Then set up davfs2 credentials, the ssh host alias and a cron job, see [Installation](#installation).

## How it works

`filesync` runs these steps:

1. Take a lock (`flock`) so that only one instance runs. If the previous run is still active, it stops and mails an error.
2. Remove leftovers of a stale WebDAV mount (`umount`, otherwise `umount -l`).
3. Mount the WebDAV share read-only with davfs2 (timeout 120 s).
4. Skip the WebDAV sync if the mount failed or the share is empty or not readable, so that `--delete` never empties the local copy.
5. `rsync --delete` from the mount to the local target, then unmount.
6. `rsync` the remote directory over ssh to its local target as a mirror (`--delete`, optional bandwidth limit `WEB_BWLIMIT`). Skipped if the remote listing is empty or unreadable, so a broken connection never empties the local copy. History of old backups is left to the backup of the local storage.
7. Mail a summary with errors and command output. The subject is `filesync OK` or `filesync ERROR`.

### Why so many safeguards

A davfs mount that stops answering leaves rsync hanging in uninterruptible sleep (state D). In my setup (Proxmox LXC container) this also blocked `lxc-info` on the host and with it the container status and the web GUI login. Hence:

- each rsync run has `--timeout` and a hard limit via `timeout -k 5m`
- ssh uses `ConnectTimeout=30` and `BatchMode=yes`
- the lock file descriptor is closed for child processes (`9>&-`), otherwise the davfs daemon inherits the lock and blocks the next run
- an `EXIT` trap always unmounts, and `HUP`/`INT`/`TERM` exit cleanly so that the trap runs

If a process still hangs on the FUSE mount, `timeout` may not be able to end it. On the host, abort the FUSE connection via `/sys/fs/fuse/connections/<N>/abort`.

## Files

| File | Purpose |
|---|---|
| `filesync` | The sync run, meant for cron |
| `config.example` | Template for `config` |

`config` holds your URLs, paths and mail address. It is not tracked by git and must be in the same directory as `filesync`.

## Requirements

- bash, `flock`, `mountpoint`, `timeout` (util-linux, coreutils)
- `davfs2`, `rsync`, `openssh-client`
- A working `mail` command, e.g. `mailutils` with a Postfix relay
- Root rights (mounting)

On Debian:

```bash
apt install davfs2 rsync openssh-client mailutils git
```

When running in an LXC container on Proxmox, the container needs FUSE (`features: fuse=1`).

## Installation

```bash
git clone https://github.com/mrasdev/filesync.git /opt/filesync
cd /opt/filesync
cp config.example config
```

1. Edit `config`: mail address, WebDAV URL, mount point, targets, remote source.
2. Create the mount point and the targets, e.g.:

   ```bash
   mkdir -p /mnt/webdav /srv/filesync/cloud /srv/filesync/web
   ```

3. Store the WebDAV credentials in `/etc/davfs2/secrets` (mode 600):

   ```
   https://cloud.example.com/remote.php/dav/files/user user password
   ```

4. Set up key-based ssh login to the remote host and a host alias in `/root/.ssh/config`, matching the host part of `WEB_SOURCE`:

   ```
   Host webspace
       HostName ssh.example.com
       User username
       ServerAliveInterval 60
       ServerAliveCountMax 10
   ```

5. Run `./filesync` once by hand and check the mail. Start it detached when testing over a shell that may close:

   ```bash
   setsid nohup bash -x ./filesync > /root/filesync-test.log 2>&1 < /dev/null &
   ```

6. Add a cron job, e.g. in `/etc/crontab`:

   ```
   00 1	* * *	root	/opt/filesync/filesync
   ```

## Notes

- Nextcloud: very large directories with many small files (e.g. build folders like `.pio` or `node_modules`) can make davfs hang. Zip them or keep them out of the synced folder.
- The mail text is written to `email.txt` in the current directory and deleted after sending (with cron: the home directory of root).

## License

MIT, see [LICENSE](LICENSE).
