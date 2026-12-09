<br />
<div align="center">
  <a href="https://github.com/flaxware/flax.system/blob/main/images/logo.png">
    <img src="https://github.com/flaxware/flax.system/blob/main/images/logo.png" alt="FLAXWARE" width="150" height="150">
  </a>

  <h3 align="center">FLAX SYSTEM</h3>

  <p align="center">
    <br />
    <a href="https://flaxware.github.io"><strong>HOME»</strong></a>
    <br />
    <br />
    <a href="https://github.com/flaxware/flax.system/blob/main/DOWNLOAD.md">Download</a>
    &middot;
    <a href="https://github.com/flaxware/flax.system/blob/main/LICENSE">View license</a>
    &middot;
    <a href="https://flaxware.github.io/flax.system">Website</a>
  </p>
</div>

**Flax system** (Flax OS) is a complete unified Unix-like operating system using Linux kernel engineered around 6 ideals and follows a defense-in-depth security model, layering multiple protections to reduce attack surfaces, it combines multiple proven cybersecurity paradigms into a single, cohesive platform while remaining suitable for everyday general-purpose computing, built to trust. COSMIC interface gives you productive, modern, unique and beautiful experience while not going to much on your resources. Flax OS is third temple of UNIX rebuild from ashes, for example, default shell is fully POSIX based, which aligns with ideals such as being portable. This is the sacred return of the universal UNIX idea using its own ideals, security is built in, not optional. Modular components build hierarchy, which is natural for us, this is not a weird aesthetic, this is system hygiene. POSIX, SUS and LSB are "standard X" bible in addition to ideals.
> _Turn your computer into a **supercomputer**._

# Architecture
For now that architecture are plans.
| **Feature** | **Component** | **Notes** |
|---|---|---|
| Family: | Unix-like | We wish to get UNIX certified |
| Kernel: | Redox | Rust based |
| Kernel type: | Microkernel | Monolithic performance with microkernel flexibility |
| Interface: | COSMIC | Stacking and tilling, with glass and neon. |
| Shell: | _xsh_ | Aims to be POSIX-first |
| Userland: | Custom | Classic Redox Rust based ecosystem |
| Packaging: | _superpkg_, _ultrapkg_ | _xpkg_ click and install, _ppkg_ for _ultrapkg_ is inpired BSD ports collections and includes only source and compiles into _xpkg_ |
| Keys: | **Super** | On our system **super** key is in place of **win** |

## Philosophy
### Ideals
Our ideals are being:
| **Ideal** | **Description** |
|---|---|
| General | All at once software in a form of a unified system for every purpose |
| Efficient | Lightweight; reliability and stability, support old hardware, make old modern new |
| Perfect | Configured to have no need to set up each time |
| Flexible | The user is free to do whatever he wants, that includes being open source |
| Portable | Modular and hierarchical, POSIX based, live boot, _/etc_ is registry, mutation of old standards |
| Safe | Offense and defense, we offer both, real security comes from understanding both sides. |
> _Minimalism, but with attention to detail..._

### Principles
- Everything is a file
- Bring as much as you can into userspace
- Security is built in, not optional
- Be suitable for any reason
- Keep as much portability as possible unless conflicts with others

### Project goals
- Be fully POSIX compliant.
- Become UNIX certified.
- Become mainstream Unix distro.
- Deliver a secure-by-default system.
- Make advanced cybersecurity concepts accessible to anyone.
- Provide a reliable platform for secure computing and everyday use.
> _The best way to learn our system is by tweaking and overstanding its security._

## Kernel
| **Space** | **Component** | **Baseline** | **Layered** |
|---|---|---|---|
| Userspace | _vkernel_ | **Service subsystem:** file-like services | **Environment subsystems:** POSIX, Linux with security APIs of OpenBSD |
| Kernelspace | _Redox_ | **Kernel subsystems:** Mach-style IPC, kernel services, memory management, file systems, I/O | **Modular subsystems:** security, drivers |

# History
## 1960s: Multics
### Multix
Father of Unix.

## 1970s: Unix time
Unix time begins at 00:00:00 UTC on 1 January 1970.
### C rewrite
Moving an operating system to a high-level language was a major break from the norm. Most systems at the time were written in assembly.
### Pipes
McIlroy had proposed the idea years earlier, and the feature became a core part of the "do one thing well" philosophy.
### BSD sparks
Unix moved into universities because AT&T was restricted by a consent decree and licensed it for a small fee.
### BSD light
BSD began as add-ons to AT&T's Unix and became a separate lineage that is still alive in FreeBSD, DragonFly BSD, NetBSD, OpenBSD, and XNU partially.
### Bourne bounce
Seventh Edition introduces the Bourne shell, and it becomes the ancestor of the modern POSIX shell; The Seventh Edition is often treated as the common ancestor of most later Unix systems.

## 1980s: Unix wars
### Fragmentation
Microsoft ships Xenix, its licensed Unix for microcomputers; Xenix was one of the most widely deployed Unix variants on early Intel PCs, and it was later sold to SCO.
### GNU and System V spark
Richard Stallman announces the GNU project, and AT&T releases System V at the same time. GNU deliberately spelled out "GNU's Not Unix" as a recursive acronym, and its tools later powered Linux.
### System V fire
The AT&T breakup lets the company sell Unix commercially. Before this, AT&T was barred from competing in computing, which is why Unix stayed largely academic.
### Mach sparks
Mach, a microkernel, is developed at Carnegie Mellon; Mach later became part of the GNU Hurd and XNU kernel used in macOS and iOS.
### Minix, the important inspiration
Andrew Tanenbaum releases MINIX, a Unix-like system built for teaching. MINIX inspired Linux and was the reason many students learned operating system design from a working kernel.
### POSIX, solution to wars
IEEE publishes POSIX 1003.1, and Richard Stallman suggested the name. POSIX is still the standard that Linux and BSD systems aim to follow.
### Fruity Unix
Apple releases A/UX, a Unix for the Macintosh. It was the first time Apple shipped a full Unix, and it was a precursor to later Mac Unix work.
### NeXTStep, literally next step
NeXTSTEP is real hybrid built on Mach and BSD, is released. Steve Jobs's NeXT company later became the basis for macOS when Apple acquired it in 1997.

## 1990s: Unix-like, everyone did like
### Linux
Linus Torvalds announces Linux 0.01 on comp.os.minix on 25 August. His post said it was "just a hobby, won't be big and professional."
### Not Unix
Plan 9 from Bell Labs is released, and Linux moves to the GPL. Plan 9 treated almost everything as a file in a unified namespace, and it is seen as a research successor to Unix.
### Less is more
USL vs BSDi lawsuit over BSD code is settled. The settlement removed a small number of files, and that ruling helped BSD development continue.
### BSD reloaded
386BSD splits into FreeBSD and NetBSD.
### Penguin unifies
Slackware and Debian's first releases appear. Slackware is one of the oldest surviving Linux distributions.
### Unix wars are done
The UNIX 95 certification program is introduced by X/Open, and the trademark is now managed by The Open Group. Certification requires passing a costly test suite, which is why very few Linux-based systems have ever been certified.
### BSD king
OpenBSD forks from NetBSD, with a strong focus on security. OpenBSD is known for its audit culture, and it introduced features such as OpenSSH.

## 2000s.1: Darwin (XNU)
### Forbidden fruit
Apple open-sources Darwin, which includes the hybrid XNU kernel. XNU combines Mach and BSD parts, and it is the reason macOS is UNIX-certified.
### X
Mac OS X is released. Mac OS X 10.5 Leopard was the first Apple release certified as UNIX 03 in 2007.
> _Because it's about evolution_

## 2000s.2: Dragons
### DragonFly
DragonFly BSD forks from FreeBSD 4.8, and it later adds the vkernel. Its founder, Matthew Dillon, built a virtual kernel for running kernels inside user space.
### Sunrise
Sun open-sources Solaris as OpenSolaris. After Oracle bought Sun in 2010, the community forked it into illumos.
### DroidWare
Android ships on a Linux-based kernel. Android is the most widely deployed Unix-like system on Earth, although it is not certified as UNIX.

## 2010s: Unix temple assembling
### Qubes of metatrone
The Qubes project is announced, built on the Xen hypervisor. The Xen hypervisor is what makes the isolation possible, and each app runs in its own domain.
### Metal rust
Redox OS, a Unix-like microkernel written in Rust, begins. It is a modern attempt to reimagine the Unix model with memory safety.
### Third temple of god
Davis began the project in the 1990s under the name LoseThos and renamed it TempleOS in 2005. The last release, version 5.03, came out in 2017, and Davis died in August 2018. Its graphics are limited to a 640×480, 16-color display, and it uses its own compiled language, HolyC, holy sea, which is a variant of C, it's also used as a system shell. The whole system is roughly 100,000 lines of code, and Davis released it into the public domain. Its design is an extreme version of Unix's "small and understandable" philosophy, but it rejects nearly everything else about Unix, including security boundaries and the network. It is still widely studied as a single-author, end-to-end system. Davis saw the system as a "Third Temple," a place of worship dedicated to God, and he described it as a divine revelation rather than just software. He said he received guidance for its design through visions and dreams, and he described its purpose as spiritual. They shaped nearly every design decision.

## 2020: Pre-Flax
### Studies
From ancient UNIX the **sticky bit** (octal 1000) now has a holdover in Linux, it was possible (in ancient Unix) to mark executable file "not swapable", kernel ignores the **sticky bit**, but if applied to directory, it prevents flexible users from deleting or renaming files.
### Believes
We believe that Linus Torvalds hadn't actually written Linux from scratch, but rather reused source code of MINIX itself to have working code base. As the development progressed, MINIX code was gradually phased out completely. We think so because of the MINIX book.
### Sparks
Taken from BSD, using *ps* options without the leading dash invokes the command with "BSD style" behavior. The Linux version of the *ps* program found in several different UNIX implementations. _top_ is used instead of graphical versions or _htop_ because it is faster than and it consumes far less system resources. After all our monitor program shouldn't be the source of shutdown we are trying to find.
> _Think flaxible, do secure._

## 2021: Flax
Work on **Flax** started in December 2021, with desktop users being the target while being security-first, there was a big research done to build a system, many desktop environments were on our eye, the interface before _COSMIC_ was _xfce_ themed and called _xfce-trinity_ then _nitro-trinity_. At first the idea was to use OpenBSD as a base, then Redox, then XNU, but we decided to keep Linux kernel, in future we are planning to adapt it to our architecture plans. Diamond shaped logo came from **super** key on our system, purple color comes as a metaphor to two pills from Matrix movie being mixed, red is offense, blue is defense. The idea for ideals comes from "The C++ Programming Language" book.
> _We try to keep **Flax** as "Unixy" as possible while allowing it to mutate like BSD is genetically UNIX._

## 2026: Flaxware
The name **Neo** for first **Flax OS** was inspired by Matrix movie, the main meaning of **Neo** is new, it's evolution as Steve Jobs said about Darwin.

## Influence
| **Feature** | **Inspired by** | **Implementation** |
|---|---|---|
| _xkernel_ | XNU, Redox, OpenBSD, Dragonfly BSD, Linux, NT | XNU-style hybrid with OpenBSD security features, Mach-style IPC from Redox, _vkernel_ from DragonFly BSD, Linux modules |
| Registry | Windows, GNU Guix System | Plain text is sacred, _/etc_ is a unified single place for system wide configuration |
| Access model | UNIX, and other Unix-like | Least privilege, mandatory access, users own files and directories |
| FlaxBox | Knox from Samsung, Qubes OS, Whonix | Isolation; containers and virtual machines |
| FlaxNet | Tails, Whonix, Kodachi | Firewall, Tor, VPN, DNS encryption, MAC address randomization |
| FlaxDefender | Bitdefender, ESET, and other anti-viruses | Anti-virus, cleaner, and metadata detox |
| FlaxWin | Windows, CatchyOS | Using Wine, Proton and dedicated technologies allows you to run _.exe_ files |
| Fenyx | Tor browser, Brave, Librewolf | Browser based on Librewolf; with Tor, containers, and protected fingerprints |
| SploitWare | Metasploit, Kali Linux, Parrot OS | Framework for penetration testing, all in 1 software |
| Live boot | Unix-like: Tails, Kodachi and NomadBSD style | Optional persistent mode |
| Hierarchy | UNIX | File systems and repositories are made in tree-like architecture |
| Modularity | UNIX, NetBSD | Code is separated into hardware dependent and independent reusable bricks building hierarchy, software repositories separate it's components into multiple packages |
| _xsh_ | POSIX, SUS | _dash_ for _sh_ scripts, _zsh_ in _emulate sh_ mode as interactive, _bash_ for shebang; keeps only 50 last commands of command-line history, that shows security paranoia level. |
| System builder | Debian | _live-build_ is a tool used to package system into a single unified ISO file |
| _superpkg_ | Windows, MacOS / OS X, Debian, GNU Guix System, NixOS | _.xpkg_ files as _.exe_ or _.pkg_, _.dmg_ from MacOS with GNU Guix / Nix style, _.ppkg_ are portable like _.appimage_ |
| _ultrapkg_ | BSD, Void Linux | BSD ports collections style |
| Everything is a file | UNIX, Plan 9, Redox | File-like services and other examples |
| Ideals | C++, UNIX | They are the main philosophy |

## Versions
### Latest
| **Version** | **Codename** | **Build** | **Date** |
|---|---|---|---|
| FLAX SYSTEM I | Neo | 80 | 2027 |
### 1.0 Neo

