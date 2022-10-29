# Things to know when choosing a container engine

Container engines (or runtimes) run atop the host architecture (infrastructure/hardware) **and** operating system. They make possible OS-level virtualization. Note that Docker Engine runs on Linux only. I'm unsure how Docker Windows containers run in production.

| OS | Docker Desktop runs on | Docker Engine runs on
| - | - | -
| Windows | 🟢 Windows containers — native? 🟢 Linux containers — Microsoft WSL2 Linux distro | 🟡 Need to install/manage own Linux VM — can you configure to point to Linux subsystem?
| Linux | 🟢 Native? | 🟢 Native?
| Mac | 🟡 Included/packaged Linux VM | 🟡 Need to install/manage own Linux VM

### Difference between running directly on the OS and running in a container

> A computer program running on an ordinary operating system can see all resources (connected devices, files and folders, [network shares](https://en.wikipedia.org/wiki/Shared_resource), CPU power, quantifiable hardware capabilities) of that computer. However, programs running inside of a container can only see the container's contents and devices assigned to the container.

[Source](https://en.wikipedia.org/wiki/OS-level_virtualization)

# Things to know when choosing an official image

The biggest surprise to me was how much the host machine influences image selection and needs. Containers abstract/port much, but are still very host-dependent (the host OS and container share the kernel). There are basics the container engine (typically Docker) can't account for. They are even more host-dependent than VM images, which only need to know underlying architecture. Containers use the host machine's OS resources in addition to architecture.

* You need to know the __architecture__ of the host machine (32 vs. 64 variants — [Docker supports a specific list](https://github.com/docker-library/official-images#architectures-other-than-amd64)) — Windows system type: 64-bit operating system, x64-based processor
* You need to know the __operating system__ — Docker Desktop supports both Windows and Linux containers so typically this is not a limitation, but if you are on Windows you may need to set up or update the Linux subsystem, and think about how your container will work in production with a Linux server
* You may need to know the specific __operating system version__ of the host (Windows: 20H2, 21H2, etc)
* Note that some languages run best on Linux — even [Microsoft discourages running Node.js on Windows](https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-wsl) and encourages users to use the Linux subsystem for development and actual Linux for production
* Docker Hub is a popular vetted registry for open source operating systems and languages, and the [Microsoft Artifact Registry](https://mcr.microsoft.com/en-us/) is the official Microsoft registry — this is new

### What containers can do
🟢 Use the underlying host kernel to run many separated apps

🟢 In case of Linux OS, use different distributions

🟢 Mostly sandbox apps from language versions and peer services/networks that might otherwise collide if developing multiple apps in the same raw OS

🟡 Unsure if good security sandbox solution?

### What containers can't do
🔴 Use an OS different from the host OS (unless VM installed)

🔴 Completely standardize a dev and production environment where key host machine differences exist

