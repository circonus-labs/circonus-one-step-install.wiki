# Debugging `nad`

If nad the nad process fails/stops for some reason, Try running it manually as so:

## Debian & Ubuntu
```
export PATH="/opt/circonus/embedded/bin:$PATH"
export NODE_PATH="/opt/circonus/lib/node_modules"
source /etc/default/nad
/opt/circonus/sbin/nad $NAD_OPTS
```

## RHEL based
```
export PATH="/opt/circonus/embedded/bin:$PATH"
export NODE_PATH="/opt/circonus/lib/node_modules"
source /etc/sysconfig/nad
/opt/circonus/sbin/nad $NAD_OPTS
```

# Systemd

On systems using systemd (Ubuntu/RHEL/CentOS) use sysctrl to start/stop nad.
Eventhought there is an init script `/etc/init.d/nad` might be installed.

# API Token

Make sure to allow nad to use the API token you provided. By either setting the "Default App State" to "Allow" (default) or manually authorizing the application.