# Steps to creating and configuring your first Vagrantfile

## Folder and file structure

The first and most important part of your configuration, will be the folder structure and where you store your files.

I have chosen a local route for this project, but you can get similar results by using existing instances of automation systems, cookbooks, simple web services offering .txt files, etc.

I have a secondary drive on this computer, and therefore am configured to install vagrant on drive `D:vagrant`

The virtual machines are created underneath my `d:\vagrant_builds\builds` folder

The files I intend on provisioning my virtual machines with, is under `d:\vagrant_builds\provisioning_files`

```
.
├── builds
│   └── debian9_insurgency
│       └── Vagrantfile
└── provisioning_files
    ├── debian
    └── steamcmd_insurgency
        ├── insurgency_launch
        ├── insurgency_update
        ├── server_configuration
        │   ├── Admins.txt
        │   ├── Game.ini
        │   ├── MapCycle.txt
        │   └── server.cfg
        └── steamcmd_581330.service
```

## Creating your template virtual machines

Vagrant is run from the command line, so you will need to open an administrative Powershell prompt.

You will want to work your way to the directory you intend on starting your first build.

`cd d:\vagrant_builds\builds`

Now I need to run the following command, so that the debian9 image is brought down from their website

`vagrant init generic/debian9`

This will create a virtual machine under the `D:\vagrant\.vagrant\machines\default\hyperv\Virtual Hard Disks\` path.

The filename is: `generic-debian9-hyperv.vhdx`

When vagrant is run against VirtualBox, you would get a differently formatted virtual disk.

## Creating a Vagrantfile, and building a first test machine

Once the download is complete, and you can use your Powershell session, you will want to create a new file in the path that you are currently working from.

`d:\vagrant_builds\builds\debian9_test`

Now type the following command:

`vagrant up`

This will give you a message asking you to create a file.  You want to say OK