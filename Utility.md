COSI comes with a utility located at `/opt/circonus/cosi/bin/cosi`

```
$ /opt/circonus/cosi/bin/cosi help

  Usage: cosi [options] [command]


  Commands:

    check       COSI check actions
    graph       COSI graph actions
    worksheet   COSI worksheet actions
    rulesets    Manage Alert rule sets
    plugin      Manage agent plugins
    template    COSI check & graph template actions
    broker      Circonus broker information actions
    register    Register host using COSI templates & configuration
    reset       Remove COSI checks, graphs, and worksheets
    help [cmd]  display help for [cmd]

  Options:

    -h, --help     output usage information
    -V, --version  output the version number

COSI Utilities

A suite of tools for working with COSI checks, graphs, and worksheets.
The context of these tools is this host. Meaning, limited to what checks,
metrics, graphs, and worksheets were created by COSI on this host.

For example:

	$ cosi check list

Will list the checks for this host which were created with this tool.
There may be other checks in Circonus which were not created by COSI.
```