## Installation hooks

There are currently two hooks available to perform custom actions before and after NAD installation. These can be used to install additional plugins or alter the agent.

### Pre hook

Run before NAD package installation. If the file exists and is executable, it will be run, errors will be ignored.

Location: `/opt/circonus/cosi/agent_pre_hook.sh`


### Post hook

Run after NAD package installation. If the file exists and is executable, it will be run, errors will be ignored.

Location: `/opt/circonus/cosi/agent_post_hook.sh`


---

For an example of post hooks, see the [example/](https://github.com/circonus-labs/circonus-one-step-install/tree/master/example) directory in this repository. Specifically the [CentOS](https://github.com/circonus-labs/circonus-one-step-install/tree/master/example/provision/roles/cosi) tasks and files in the cosi role.
