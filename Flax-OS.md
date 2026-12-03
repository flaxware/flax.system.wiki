![alt](url)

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

**Flax system** (Flax OS, FlaxWare Linux) is a complete unified Unix-like operating system using Linux kernel engineered around 6 ideals and follows a defense-in-depth security model, layering multiple protections to reduce attack surfaces, it combines multiple proven cybersecurity paradigms into a single, cohesive platform while remaining suitable for everyday general-purpose computing, built to trust. COSMIC interface gives you productive, modern, unique and beautiful experience while not going to much on your resources. Flax OS is third temple of UNIX rebuild from ashes, for example, default shell is fully POSIX based, which aligns with ideals such as being portable. This is the sacred return of the universal UNIX idea using its own ideals, security is built in, not optional. Modular components build hierarchy, which is natural for us, this is not a weird aesthetic, this is system hygiene. POSIX, SUS and LSB are "standard X" bible in addition to ideals.
> _Turn your computer into a **supercomputer**._

# Architecture:
| **Feature** | **Component** | **Notes** |
|---|---|---|
| Family: | Unix-like | We wish to get UNIX certified |
| Kernel: | Linux | Modified to be XNU-style hybrid, microkernel part is in Mach and Redox style with OpenBSD security features |
| Base: | Debian | Testing |
| Interface: | COSMIC | Modified |
| Shell: | _xsh_ | _dash_ for _/bin/sh_ scripts, _zsh_ in POSIX _sh_ emulation mode as interactive, _bash_ as secondary shell for _/bin/bash_ shebang |
| Userland: | GNU | with OpenBSD style configuration |
| Packaging: | _superpkg_, _ultrapkg_, _flatpak_ | _superpkg_ is front-end for apt with _nix_ style, _ultrapkg_ is inpired BSD ports collections |
| Keys: | **Super** | On our system **super** key is in place of **win** |

## Influence:
### From itself:
_top_ is used instead of graphical versions or _htop_ because it is faster than and it consumes far less system resources. After all our monitor program shouldn't be the source of shutdown we are trying to find.
The best way to learn our system is by tweaking and overstanding its security.
We try to keep Flax system as "Unixy" as possible while allowing it to mutate like BSD is genetically UNIX.
Shell on Flax keeps only 50 last commands of command-line history, that shows security paranoia level.

### Inspirations:
| **Feature** | **Inspired by** | **Implementation** |
|---|---|---|
| Kernel | XNU, Redox, Mach, Minix, Linux | Hybrid microkernel with OpenBSD security features like kernel randomization, Mach IPC like in Redox, Linux modules with SELinux, FreeBSD jails, GNU Hurd system services, driver communication layer in kernelspace while drivers are in userspace mode, modules are the features to add to microkernel |
| Registry | Windows, GNU Guix System | Plain text is sacred, _/etc_ is a unified single place for system wide configuration, symbolic links exist as _reg_ and _registry_ |
| Access model | UNIX, and other Unix-like | Least privilege, mandatory access, users own files and directories |
| FlaxBox | Knox from Samsung, Qubes OS, Whonix | Isolation with password required; containers and virtual machines |
| FlaxNet | Tails, Whonix, Kodachi | Firewall, Tor, VPN, DNS encryption, MAC address randomization |
| FlaxDefender | Bitdefender, ESET, and other anti-viruses | Anti-virus, cleaner, and metadata detox |
| FlaxWin | Windows, Steam OS | Using Wine, Proton and dedicated technologies allows you to run _.exe_ files |
| Fenyx | Tor browser, Brave, Librewolf | Browser based on Librewolf; with Tor, VPN, Bittorrent and containers |
| SploitWare | Metasploit, Kali Linux, Kodachi, Parrot OS | Framework for penetration testing, all in 1 software |
| Live boot | Unix-like: Tails, Kodachi and NomadBSD style | Optional persistent mode can be achived through FlaxBox, fully erases RAM after ejecting USB |
| Hierarchy | UNIX | File systems and repositories are made in tree-like architecture |
| Modularity | UNIX, NetBSD | Code is separated into hardware dependent and independent reusable bricks building hierarchy, software repositories separate it's components into multiple packages |
| System builder | Debian | _live-build_ is a tool used to package system into a single unified ISO file |
| _superpkg_ | Windows, MacOS / OS X, Debian, GNU Guix System, NixOS | _.xpkg_ files as _.exe_ or _.pkg_, _.dmg_ from MacOS with GNU Guix / Nix style, _.ppkg_ are portable like _.appimage_ |
| _ultrapkg_ | BSD, Void Linux | BSD ports collections style |
| Everything is a file | UNIX, Plan 9 |  |
| Ideals | C++, UNIX |  |

[text](url)
# Ideals:
Our ideals are being:
| **Ideal** | **Description** |
|---|---|
| General | All at once software in a form of system for daily tasks |
| Efficient | Lightweight; reliability and stability, support old hardware, make old modern new |
| Perfect | All at once software in a form of system for daily tasks |
| Flexible | All at once software in a form of system for daily tasks |
| Portable | Modular and hierarchical, POSIX based, live boot, _/etc_ is registry |
| Safe | Offense and defense, we offer both, real security comes from understanding both sides. |
> _Minimalism, but with attention to detail..._

## Project goals:
- Be fully POSIX compliant.
- Become UNIX certified.
- Become mainstream Linux distro.
- Deliver a secure-by-default system.
- Make advanced cybersecurity concepts accessible to a wider audience.
- Provide a reliable platform for secure computing and everyday use.

# Versions:
| **Version** | **Codename** | **Latest build** |
|---|---|---|
| FLAX SYSTEM I | Neo | 80 |

## History:
**Flax** started in December 2021, with desktop users being the target while being security-first, there was a big research done to build a system, many desktop environments were on our eye, the interface before _COSMIC_ was _xfce_ themed and called _nitro-trinity_ then _xfce-trinity_. At first the idea was to use OpenBSD as a base, then Redox, was also in mind. Diamond shaped logo came from **super** key on our system, purple color comes as a metaphor to two pills from Matrix movie being mixed, red is offense, blue is defense. The idea for ideals comes from "The C++ Programming Language" book.

We believe that Linus Torvalds hadn't actually written Linux from scratch, but rather reused source code of MINIX itself to have working code base. As the development progressed, MINIX code was gradually phased out completely. From ancient UNIX the **sticky bit** (octal 1000) now has a holdover in Flax, it was possible (in ancient Unix) to mark executable file "not swapable", kernel ignores the **sticky bit**, but if applied to directory, it prevents flexible users from deleting or renaming files. Taken from BSD, using *ps* options without the leading dash invokes the command with "BSD style" behavior. The Linux version of the *ps* program found in several different UNIX implementations.

