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
| **Feature** | **Component** | **Notes** |
|---|---|---|
| Family: | Unix-like | We wish to get UNIX certified |
| Kernel: | _xkernel_ | XNU-style with vkernel |
| Kernel type: | Hybrid | Monolithic performance with microkernel flexibility |
| Interface: | COSMIC | Stacking and tilling, with glass and neon. |
| Shell: | _xsh_ | Aims to be POSIX-first |
| Userland: | GNU | Classic ecosystem |
| Packaging: | _superpkg_, _ultrapkg_, _flatpak_ | _xpkg_, _ppkg_, _ultrapkg_ is inpired BSD ports collections |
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
- Become mainstream Linux distro.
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

## 2000s: Darwin (**XNU**)
> _Because it's about evolution_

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
> We try to keep **Flax** as "Unixy" as possible while allowing it to mutate like BSD is genetically UNIX.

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
| **Version** | **Codename** | **Build** | **Date** |
|---|---|---|---|
| FLAX SYSTEM I | Neo | 80 | 2027 |

