# Circonus One Step Install (cosi)

The purpose of COSI is to simplify the most rudimentary task both new and existing users face - _getting metrics flowing from a new host into Circonus_. The goal is to provide a cut-n-paste command that reduces the following to _one step_ without inhibiting customization and orchestration/automation.

1. Select an agent
2. Install the agent
3. Configure the agent to expose metrics
4. Start the agent
4. Create a check to retrieve/accept the metrics from the agent
5. Enable basic system metrics
6. Create graphs for each of the basic metric groups (e.g. cpu, memory, disk, network, filesystem, etc.)
7. Optionally, create a worksheet containing the basic graphs so there is a unified view of the specific host

Given the objective, cosi must be opinionated regarding certain steps. The [Circonus Node Agent](https://github.com/circonus-labs/nad) (NAD), is the agent cosi supports. Much of cosi is _template_ based to enable customization, the standard templates strive to provide _sensible_ defaults.

There are two distinct components within the [cosi repository](https://github.com/circonus/circonus-one-step-install). The **site** and the **installer**. The site is comprised of a node script providing a simple API to serve the installer itself, [check, graph, worksheet] configuration templates, and pointers to the [NAD packages](http://updates.circonus.net/node-agent/packages/) available form Circonus. The installer is composed of a shell script which interacts with the site to orchestrate the installation process.

The cosi installer has been run on (currently supports):

* CentOS 7.2 x86_64
* CentOS 7.1 x86_64
* CentOS 6.7 x86_64
* CentOS 6.6 x86_64
* CentOS 6.3 x86_64
* CentOS 5.4 x86_64
* RedHat 6.5 x86_64
* RedHat 7.2 x86_64 (tested on aws ec2 instance using amazon's redhat7 ami)
* OmniOS r151014 amd64
* Ubuntu 16.04 x86_64
* Ubuntu 14.04 x86_64
* Ubuntu 12.04 x86_64
* Debian 7.11 x86_64
* Debian 8.7 x86_64

> **Important note for NAT**: If using the `--agent pull` cosi-install command line parameter - ensure the Circonus Broker will be able to connect to the host on TCP port 2609. (e.g. An AWS security group.) The default mode for a cosi NAD installation is `--agent reverse` - where the host connects to the Circonus Broker rather than the Circonus Broker connecting to the host.
> 
> Note that the **Play** functionality in the Circonus UI is limited when metrics are being sent(**pushed**) from a system to a Circonus Broker rather than being actively requested(**pulled**) from the system by the Broker.

In _theory_, the other point releases (of CentOS 5,6,7) and x86 architectures of the above releases are also supported but they **have not** been tested yet (2016-05-20). If you require that a specific OS distribution release/architecture be supported urgently, please post a message in the Circonus Labs Slack #tools channel([web](https://circonus-labs.slack.com/messages/tools)|[desktop](slack://circonus-labs.slack.com/messages/tools)) or send an email to [support@circonus.com](mailto:support@circonus.com?subject=COSI x86 support request) with specifics regarding the distribution and version.

The cosi site has been tested on:

* OmniOS r151014
* CentOS 7.2 x86_64
* Ubuntu 14.04 x86_64
 
> **Note:** The cosi site is **optional**. It does not need to be installed unless customization to support a specific environment is needed, or, the hosts in the environment are not able to access the internet. Circonus provides, and maintains, a public cosi site at [onestep.circonus.com](https://onestep.circonus.com/).

**Running into issues?** Check out the [Troubleshooting](https://github.com/circonus-labs/circonus-one-step-install/wiki/Troubleshooting) section.