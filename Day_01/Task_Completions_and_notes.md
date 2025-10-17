## Completion Checklist

- [x]  Understand what Linux is and its history
- [x]  Can explain the role of the Linux kernel
- [x]  Know major Linux distributions and their use cases
- [x]  Understand the difference between kernel and distribution
- [x]  Familiar with package management concepts and commands
- [x]  Understand the Linux ecosystem and GNU Project
- [x]  Recognize Linux’s importance for DevOps/SRE/Cloud roles
- [ ]  Successfully launched and connected to two Linux instances
- [ ]  Ran basic commands and a simple script in the lab
- [ ]  Completed the challenge question for deeper insight


### Understand what Linux is and its history
- Unix operating system was developed by Bell labs and it was a proprietary OS. with restricted access to its source code under commercial licenses.
- **1983 Richard Stallman(Programmer at MIT) launched GNU project** to create a completely free and open-source Unix-like operating system. 
- GNU is "GNU Not Unix" was inspired by Unix but not Unix i.e not proprietory.
- By the early 1990s, GNU had provided many essential components—like compilers, libraries, and utilities—but lacked a working kernel.
- **1991 – The Birth of the Linux Kernel**: Linus Torvalds a computer science student at the University of Helsinki,  created the first version of the Linux kernel (version 0.01) as a hobby project. When Torvalds posted his code online and invited collaboration, developers around the world contributed, quickly transforming it from a personal project into a global open-source effort.
- **1993 – Debian and the Rise of Distributions**: As Linux grew, various developers began packaging the kernel with GNU utilities and tools into complete operating systems called “distributions.” Debian, founded in 1993 by Ian Murdock, became one of the first community-driven Linux distributions
- **1994 – Linux Kernel 1.0 Released**: In March 1994, Linus Torvalds released Linux kernel 1.0, marking its first stable, production-ready version.
- **2000s – Expansion and Adoption**: Tech companies recognized its stability, security, and scalability, making it the preferred choice for web hosting and enterprise infrastructure. Projects like Apache, MySQL, and PHP made the LAMP stack (Linux, Apache, MySQL, PHP/Perl/Python) the backbone of the internet. By the end of the decade, Linux powered most of the world’s supercomputers.
- **2010s – Linux Everywhere**: In the 2010s, Linux expanded beyond servers into consumer and mobile spaces. Google’s Android operating system, which runs on the Linux kernel, became the world’s most widely used mobile OS. Cloud computing platforms such as AWS, Microsoft Azure, and Google Cloud relied heavily on Linux, and technologies like Docker and Kubernetes revolutionized software deployment using Linux containers.

### What is Linux?
- Linux is a open-source Unix like Operating System Kernel.
- Linux Kernel is Monolith kernel intentionally build for higher Performance, as to reduce time by doing direct function calls in same system.
- Linux supports **loadable kernel modules (LKMs)**—pieces of code (like device drivers or file systems) that can be dynamically inserted or removed from the kernel at runtime, without rebooting.
### Role of Linux Kernel.
It manages/controls:
1. **Process Management**
2. **Memory Management**
3. **File System Management**
4. **Network Management**
5. **Managing Device Drivers**

#### Kernel Space VS User space
**Kernel Space**:  Privileged mode, Unrestricted access to the hardware resources (CPU, Memory, I/O devices)
**User Space**: Restricted Mode,  for user applications and utilities. Apps here cannot directly access hardware to maintain security and stability—preventing a buggy app from crashing the kernel or compromising the system.

#### What does `sudo apt update` do?

- It **fetches the latest lists of available software packages** and their versions from your configured repositories (online sources).
- This command **updates your local cache (index) of what packages are available and their current versions**, but it **does not install or upgrade any software yet**.
- Think of it as refreshing your software catalog so your system knows if there are updates.
#### What does `sudo apt upgrade` do?

- It **uses the updated package lists from `apt update` to upgrade the installed packages** on your system to their latest available versions.
- It only upgrades packages already installed — it doesn't add or remove packages.
- It ensures your installed software is up-to-date with security patches, bug fixes, and improvements.
#### How they work together
- You usually run `sudo apt update` first to get the latest package info.
- Then run `sudo apt upgrade` to apply available upgrades.

#### Summary

|Command|What it does|Changes system software?|
|---|---|---|
|`sudo apt update`|Refreshes package lists from repositories|No|
|`sudo apt upgrade`|Upgrades installed packages to latest versions|Yes|

### Linux Kernel and Linux Distributions

- The **Linux kernel** is the essential core that directly manages hardware and system processes.

- A **Linux distribution** is the full operating system based on the Linux kernel plus a curated set of software, tools, and user interfaces that make the system functional and user-friendly.

### Visualizing the Linux Ecosystem
![[Pasted image 20251017190704.png]]