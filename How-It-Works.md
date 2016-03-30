# How cosi works



1. Log into [Circonus API tokens](https://login.circonus.com/user/tokens)
2. Next to each token (if there aren't any, click [New API Token +] button to add one) there is an _information_ icon (i). Click it to expose the cosi command for that token. ![token page](token-page.png)
3. Select and copy the command
4. Run the installer command on a host


## What does the installer do?

1. Attempt to determine the operating system specifics (type, distribution, version, and architecture)
2. Make a request to cosi-site asking what package to install for the specific operating system (the site will respond with the specific NAD package URL or indicate the operating system is not supported and installation will stop.)
3. Download the NAD package
4. Install the NAD package
5. Download the cosi utilties tar.gz file
6. Unpack the cosi utilities
7. Run the cosi registration utility to register the host
8. The cosi registration utility will:
	1. Verify the Circonus API credentials
	2. Check the Circonus Broker
	3. Fetch the available metrics from NAD
	4. Fetch the standard configuration templates for check, graphs, and worksheet
	5. Create configuration for check
    6. Create configurations for graphs
    7. Create configuration for worksheet
	8. Activate metrics required by graphs (in check configuration)
	9. Create check with Circonus API
   10. Update graph configs and create graphs using Circonus API
   11. Create worksheet with Circonus API


The source code for the installer and cosi utilities is all available in [this repository](https://github.com/circonus-labs/circonus-one-step-install). It will be collaboratively maintained by Circonus and the community. There are complete examples in the **example** subdirectory that can be run locally. These examples illustrate the functionality of the cosi-installer, using orchestration, customizing the NAD installation, etc.
