## Installer command line options

```sh
./cosi-install.sh --help

Circonus One Step Install Help

Options

  --key           Circonus API key/token **${BOLD}REQUIRED${NORMAL}**

  --app           Circonus API app name (authorized w/key) Default: cosi

  [--cosiurl]     COSI URL Default: https://onestep.circonus.com/

  [--apiurl]      Circonus API URL Default: https://api.circonus.com/

  [--agent]       Agent mode. Default: reverse
                  reverse = Install NAD, NAD will open connection to broker.
                            broker will request metrics through reverse connection.
                  revonly = reverse *ONLY* ensure target will not resolve by prefixing
                            with 'REV:'
                  pull = Install NAD, broker will connect to system and request metrics
                  push = Install NAD, metrics will be sent to broker at an interval
                  Note: If NAD is already installed, installation will be skipped

  [--statsd]      Enable install of the StatsD server.
  [--statsdport]  StatsD port [8125].

  [--regconf]     Configuration file with custom options to use during registration.

  [--target]      Host IP/hostname to use as check target.

  [--broker]      Broker to use ('Group ID' from a Broker on the Brokers page in Circonus UI).

  [--noreg]       Do not attempt to register this system. Using this option
                  will *require* that the system be manually registered.
                  Default: register system (creating check, graphs, and worksheet)

  [--help]        This message

  [--trace]       Enable tracing, output debugging messages

```

## Installer options file/environment

The installer will check for an options file located at `/etc/default/cosi`. This file can be created to set environment-wide options and be pre-installed by configuration management or orchestration. These can also be set as shell environment variables when running the installer as an alternative. The below, *skeleton* configuration file, is also available from [cosi-site](https://onestep.circonus.com/install/config).


```shell
###
### Circonus One Step Install configuration
###

##
## To use:
##
## 1. Edit and customize
## 2. Deploy to /etc/default/cosi
## 3. Run cosi-install (config management, build, deployment, etc.)
##      e.g. curl -sSL http://onestep.circonus.com/install | bash -s
##

##
## Required
##

# Circonus API key *required*
#cosi_api_key=""

# Circonus API app *required*
#cosi_api_app=""

##
## Optional
##

# Circonus COSI URL
#cosi_url="https://onestep.circonus.com/"

# Circonus API URL
#circonus_api_url="https://api.circonus.com/"

# control tracing (debugging output) of the cosi-install script.
#cosi_trace_flag=0

# control cosi-install script prompting for confirmation
#cosi_confirm_flag=1

# control cosi-install script registering the system with Circonus
#cosi_register_flag=1

# registration options/customizations
#cosi_regopts_conf=""

# Node Agent mode (push|pull) default: pull
#cosi_agent_mode="pull"

# Agent package install command (derived in cosi-install script
# based on OS distribution Ubuntu=dpkg, RedHat|CentOS=rpm)
#package_install_cmd=""

# Package command arguments (for "installing" the package)
#package_install_args="--install"

## END
```

