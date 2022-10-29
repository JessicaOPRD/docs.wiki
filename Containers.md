## Things to know when choosing a container engine

Container engines (or runtimes) run atop of the host architecture (infrastructure/hardware) AND operating system. They make possible OS-level virtualization. Usually selection is limited to whichever operating systems the engine supports. Note that Docker Engine runs on Linux only. Docker Desktop supports the Microsoft Linux subsystem as a convenience feature. The Mac version ships with an underlying Linux VM. I'm unsure how Docker Windows containers run in production.

| OS | Docker Desktop runs on | Docker Engine runs on
| - | - | -
| Windows | 🟢 Windows containers — native? 🟢 Linux containers — Microsoft WSL2 Linux distro | 🟡 Need to install/manage own Linux VM
| Linux | 🟢 Native? | 🟢 Native?
| Mac | 🟡 Included/packaged Linux VM | 🟡 Need to install/manage own Linux VM

## Things to know when choosing an official image

The biggest surprise to me was how much the host machine influences image selection and needs. Containers abstract/port much, but are still very host-dependent (the host OS and container share the kernel). There are basics the container engine (typically Docker) can't account for. They are even more host-dependent than VM images, which only need to know underlying architecture. Containers use the host machine's OS resources in addition to architecture.

* You need to know the __architecture__ of the host machine (32 vs. 64 variants — [Docker supports a specific list](https://github.com/docker-library/official-images#architectures-other-than-amd64)) — Windows system type: 64-bit operating system, x64-based processor
* You need to know the __operating system__ — Docker Desktop supports both Windows and Linux containers so typically this is not a limitation, but if you are on Windows you may need to set up or update the Linux subsystem, and think about how your container will work in production with a Linux server
* You may need to know the specific __operating system version__ of the host (Windows: 20H2, 21H2, etc)
* Note that some languages run best on Linux — even [Microsoft discourages running Node.js on Windows](https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-wsl) and encourages users to use the Linux subsystem for development and actual Linux for production
* Docker Hub is a popular vetted registry for open source operating systems and languages, and the [Microsoft Artifact Registry](https://mcr.microsoft.com/en-us/) is the official Microsoft registry — this is new

