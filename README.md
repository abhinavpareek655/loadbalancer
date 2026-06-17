HAProxy has its own internal caps that sit on top of whatever the OS allows, so raising OS ulimits alone won't help if HAProxy itself is still configured low. There are three layers to handle: the `global` section of `haproxy.cfg`, the systemd unit's own file-descriptor limit (which can override what `max.sh` set), and the per-frontend/backend/server caps.

**1. `global` section — `maxconn` and `ulimit-n`**

Edit `/etc/haproxy/haproxy.cfg`:

```
global
    maxconn     100000
    ulimit-n    200000
    nbthread    4
    # log, daemon, etc. stay as-is
```

`maxconn` is the hard ceiling on total simultaneous connections HAProxy will accept process-wide. `ulimit-n` tells HAProxy how many file descriptors to request from the OS at startup — HAProxy actually computes a sane default for this from `maxconn` automatically (roughly `2 * maxconn` plus some overhead for listening sockets, the stats socket, and pipes used for splicing), so you usually don't need to set it explicitly unless you want to override that auto-calculation. If you do set it, make sure it's comfortably above `2 * maxconn`. `nbthread` lets HAProxy use multiple CPU cores (modern HAProxy uses threads, not the older `nbproc` multi-process model) — set it to your core count or close to it.

If the OS-level limit (the one `max.sh` raises) ends up lower than what HAProxy asks for, HAProxy doesn't fail to start — it logs a warning at boot and silently clamps `maxconn` down to whatever the available file descriptors allow. So this is the most common reason "I raised maxconn but it's not actually higher" — check the startup log:

```bash
journalctl -u haproxy | grep -i "maxconn\|ulimit"
```

**2. The systemd unit — this is the part that bites people**

Even after `max.sh` sets `DefaultLimitNOFILE` in `/etc/systemd/system.conf`, the shipped `haproxy.service` unit often pins its own `LimitNOFILE` explicitly, which overrides that default entirely. Check it:

```bash
systemctl cat haproxy
```

If you see a line like `LimitNOFILE=4096` or similar, that's overriding everything else. Override it with a drop-in instead of editing the packaged unit file directly:

```bash
sudo systemctl edit haproxy
```

That opens an override file — add:

```ini
[Service]
LimitNOFILE=200000
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl restart haproxy
```

**3. Per-frontend, per-backend, and per-server caps**

These are sub-limits within the global `maxconn` and are worth setting explicitly so one busy frontend or one overloaded backend server doesn't starve everything else:

```
frontend fe_main
    bind *:80
    maxconn 50000
    default_backend my_backend

backend my_backend
    balance roundrobin
    server server1 192.168.100.4:80 maxconn 20000 check
    server server2 192.168.100.5:80 maxconn 20000 check weight 1
    server server3 192.168.100.6:80 maxconn 20000 check weight 1
```

The per-server `maxconn` is especially relevant to your autoscaler setup since `set weight` only redistributes traffic proportionally between already-active servers — it doesn't cap how many connections a single backend can take if the others are down. Pairing per-server `maxconn` with the autoscaler's weight adjustments keeps any one box from getting overwhelmed mid-scale-event.

**Validating it actually took effect**

```bash
haproxy -c -f /etc/haproxy/haproxy.cfg     # syntax/sanity check before reloading
sudo systemctl reload haproxy               # reload config without dropping connections
cat /proc/$(pgrep -o haproxy)/limits | grep "open files"   # confirm the running process's actual FD limit
echo "show info" | sudo socat stdio /run/haproxy/admin.sock | grep -i maxconn   # live maxconn from the stats socket
```

That last one (via the admin socket — the same one `autoscaler.py` already talks to) is the most trustworthy check since it shows what HAProxy is actually enforcing right now, not just what's written in the config file.