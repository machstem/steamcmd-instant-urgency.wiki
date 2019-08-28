# Vagrant and HyperV configuration

Vagrant acts as an interface to your hypervisor, to automate and provision your virtual machines with shell commands, files, and other options in customizing your experience.

The first step is to install the vagrant executables on the host, giving you the ability to manage your HyperV server.

https://www.vagrantup.com/downloads.html

In my case, I required the 64 bit download at:

https://releases.hashicorp.com/vagrant/2.2.5/vagrant_######_x86_64.msi
--> where vagrant_###### is the version available on their webpage.

## Development vs Production 

This basic debian configuration leaves the server at risk to potential attacks.  It is strongly recommended that you
make the effort in hardening both the server hosting your game, the hypervisor itself, and the network it all sits on.

This guide will not be covering game server hardening, as the idea behind this project was the ability to quickly spin up a temporary game server instance.

Vagrant also has limited functionality as of this date, therefore some of the setup in getting vagrant working for you, may well depend on several other factors, such as pre-existing services that may interfere with vagrant correctly functioning.

This configuration is not meant for a live production environment, and have been recommended to use something similar to teraform if I were to take this route.

Building a virtual machine, and then separating its ability to function through vagrant is entirely feasible.  This guide will not be covering this.

## Installing vagrant plugin

Vagrant works on its own, and incredibly well developed with VirtualBox as the hypervisor.  There is HyperV support for vagrant, but certain configurations, such as the ability to create different sized drives, does not currently exist as of this writing.

The `Vagrantfile` I provide, is configured for HyperV and requires plugin installations, using a Powershell session with administrative privileges:

`vagrant plugin install vagrant-reload`

