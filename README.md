<h1 align="center">Acronis Snap Deploy 7 - Bare-Metal Imaging and Deployment for Windows 10/11</h1>

<p align="center"><i>Acronis Snap Deploy 7 is an OS deployment and disk imaging suite from Acronis built for IT administrators who need to provision or reprovision multiple Windows machines at once. It captures a master image, customizes it per machine, and pushes it to hardware through multicast, so a lab or office of identical PCs can be imaged without touching each one. It lives alongside your ticketing, endpoint management, and backup tools as the layer that gets a clean Windows install onto bare metal or a freshly wiped drive.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0969da?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Acronis Snap Deploy 7 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://khansou04.github.io/acronis-snap-deploy-7/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Acronis Snap Deploy 7

Acronis Snap Deploy 7 is a disk imaging and bare-metal deployment tool from Acronis, positioned as the OS provisioning component of the Acronis infrastructure line. What sets it apart from generic imaging utilities is that it deploys a single master image to many machines over the network in one multicast session, and it lets that same image boot on dissimilar hardware by stripping out machine-specific drivers and reinjecting the right ones at deployment time.

It was built for the situation where a room, a floor, or a fleet of Windows 10/11 PCs has to be brought to a known state quickly: fresh installs, lab resets between classes, or recovery after a drive swap. It works with full disk images, individual partitions, and OS templates, and it can layer per-machine settings such as computer name, domain join, and network configuration on top of the image. On a Windows workstation it sits next to your backup agent, your remote management console, and your PXE or boot media, handling the provisioning step those tools do not cover.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) for the management console | Windows 11 23H2 or later, 64-bit |
| CPU | 2-core x64 processor | 4-core x64 processor or better |
| RAM | 4 GB | 8 GB or more |
| Network | 100 Mbps Ethernet with PXE support | 1 Gbps or 10 Gbps switched network with multicast |
| Storage | 20 GB free for the console and image store | SSD with space for master images and logs |
| Deployment | Target machines with PXE-capable NICs or bootable media | Managed PXE environment with DHCP and TFTP configured |

## What It Does

* Captures a full disk or selected partitions from a reference machine into a reusable master image.
* Deploys that image to many target machines simultaneously over a multicast session.
* Rebuilds machines onto dissimilar hardware by detecting the target chipset and injecting matching drivers during deployment.
* Assigns machine-specific settings such as computer name, IP address, domain membership, and license keys at deploy time.
* Schedules recurring reimaging jobs so lab or kiosk machines reset to a clean state on a timetable.
* Creates bootable media and PXE configurations so target machines can start the deployment agent with no OS installed.
* Verifies deployed images and keeps logs of each machine's deployment result for auditing.

## Why It's Useful

If you have ever set up a computer lab or a batch of new office PCs, you know the slow part is not the first machine, it is the twenty-ninth. Snap Deploy turns that into one job: build a master image once, then multicast it to every target at the same time, so the whole room finishes in roughly the time one machine would take. The multicast transfer means the network carries one stream instead of twenty, which keeps the job from saturating your switch.

Hardware refresh is the other place it earns its keep. When a batch of PCs arrives with a different motherboard or storage controller, a plain image often will not boot. Snap Deploy handles that by making the image hardware-independent and injecting the right drivers on the way out, so you are not rebuilding a master from scratch every time the hardware model changes.

And for shared machines, the scheduled reimaging is what removes the daily grind. A lab that has to be wiped between classes or a kiosk that accumulates junk can be set to reset on a schedule, so the machine your users see on Monday morning is the same clean state every week without anyone walking the floor with a USB stick.

## Getting Started

1. Run the Snap Deploy installer on the administrator workstation and complete setup, then launch the Acronis Snap Deploy Management Console.
2. Open Tools > Create Bootable Media and build a PXE or USB boot image that target machines can start from.
3. Prepare one reference machine with Windows 10/11 and the software you want, then use Create Master Image to capture its disk to a network share.
4. In the management console, open Deploy Image, select the master image, add your target machines, and assign computer names and network settings.
5. Start the deployment job and watch the progress pane until every target reports success, then boot one machine to confirm it comes up with the expected configuration.

## Common Tasks

**Reset a computer lab between classes.** Capture the lab's clean state as a master image, then create a scheduled deployment job that runs at the end of each class block. Targets boot from PXE automatically and return to the captured state without an administrator present.

**Deploy to a new hardware model.** Import the drivers for the new motherboard and NIC into the Snap Deploy driver store, then deploy your existing master image to the new machines. The deployment injects the matching drivers so the image boots on the unfamiliar hardware.

**Provision a batch of new PCs at once.** Add all the new machines to a single deployment task, assign names and domain settings in the per-machine configuration, and start the multicast job. Every target receives the image in one session rather than one at a time.

**Recover a failed workstation from its image.** Boot the machine from the Snap Deploy bootable media, point it at the master image on the network share, and deploy just that one target. The machine comes back to the captured state without a full Windows reinstall.

## FAQ

### Can Snap Deploy deploy to machines with no operating system installed?

Yes. Target machines boot from PXE or from the bootable media you create, so they do not need a working Windows install to receive an image.

### Does the master image need to match the target hardware exactly?

No. Snap Deploy is designed to deploy hardware-independent images and will inject the appropriate drivers for the target machine during the deployment process.

### Can I set a different computer name for each machine in one job?

Yes. The per-machine configuration step lets you assign names, IP addresses, domain membership, and other settings individually before the deployment starts.

### What happens if a deployment fails partway through?

The console reports the result for each target in the job log, and you can redeploy only the machines that failed rather than rerunning the entire batch.

## Notes

Acronis Snap Deploy is a commercial product of Acronis International GmbH. Windows is a trademark of Microsoft Corporation. Product names and features referenced here belong to their respective owners, and behavior may differ between releases.