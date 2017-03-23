# Debugging `nad`

## NAD not running

If the nad process fails/stops for any reason, try running it manually:

### Debian & Ubuntu
```
export PATH="/opt/circonus/embedded/bin:$PATH"
export NODE_PATH="/opt/circonus/lib/node_modules"
source /etc/default/nad
/opt/circonus/sbin/nad $NAD_OPTS
```

### RHEL based
```
export PATH="/opt/circonus/embedded/bin:$PATH"
export NODE_PATH="/opt/circonus/lib/node_modules"
source /etc/sysconfig/nad
/opt/circonus/sbin/nad $NAD_OPTS
```

## Systemd

On systems using systemd (Ubuntu/RHEL/CentOS) use `systemctl` to start/stop/restart nad.

## API Token

Make sure to allow nad to use the API token you provided. By either setting the "Default App State" to "Allow" (default) or manually authorizing the application.

## Reinstalling

1. Run cosi reset to remove graphs, worksheets, dashboards, checks, and configuration files.  `/opt/circonus/cosi/bin/cosi reset -a --configs`
1. Ensure that `/etc/{sysconfig|default}/nad` does not contain any reverse configuration.
1. Re-run install.

If there are issues with starting nad, see the above troubleshooting items.
