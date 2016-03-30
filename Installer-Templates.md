## Configuration templates

Default templates are maintained in [this repository](https://github.com/circonus-labs/circonus-one-step-install/tree/master/src/content/templates). At the time of this writing the default templates available are:

* check-system
* worksheet-system
* graph-cpu
* graph-df
* graph-disk
* graph-fs
* graph-if
* graph-load
* graph-systemd
* graph-vm

The core of the naming convention is **type-id**. Type (check|graph|worksheet) and ID representing the entity for which the template exits (e.g. the *system*, *cpu*, memory *vm*, filesystem *fs*, network interfaces *if*, etc.) This naming schema is reflected in all files persisted in `/opt/circonus/cosi/registration`. 

When the files are placed into the registration directory, they will be prepended with their *category* (template|config|registration). Specifics will be postfixed to the file names, separated by the dash '-' character. For variable graphs, the specific *item* being graphed: a network interface, filesystem, or disk. Additionally, a graph configuration template may contain more than one graph so,  each graph will have an index identifier in its file name.

For example: (in `/opt/circonus/cosi/registration`)

| File | Description |
| ---- | ----------- |
| `template-graph-vm.json` | the configuration **template** for memory (VM) graphs
| `config-graph-vm-0.json` | the **configuration** for vm graph 1 (what is ***sent*** to the Circonus API to create the graph)
| `config-graph-vm-1.json` | the configuration for vm graph 2
| `registration-graph-vm-0.json` | the **registration** for vm graph 1 (what was ***received*** from the Circonus API, when the graph is created)
| `registration-graph-vm-1.json` | the registration for vm graph 2

The artifacts from each step of the process are retained, as well as logged, to ensure that troubleshooting is as efficient as possible, complete traceability. Enabling *desktop debugging* rather than needing to fully reproduce the **exact** environment and circumstances.

When issues occur send a description of the issue with a file made with: `cd /opt/circonus/cosi && tar -zcf cosi-issue.tgz log/ registration/`
