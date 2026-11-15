# `wsudo`: UAC-less sudo for Windows

## Why another sudo for Windows?
Every other sudo project I've seen requires at least one UAC prompt. This sudo
runs a system service to assign new tokens to a process and therefore you never
see a UAC prompt.

## ⚠ Use at your own risk
By using this program, you are potentially exposing your password to anyone
capable of reading from your lower-privileged terminal. While Unix sudo shares
this risk, Windows has traditionally been much more targeted by malware and by
disclosing your password in this way, you could be opening up your system to
attacks that otherwise wouldn't have been capable of acquiring administrator
privileges. If you want to use this program, that is up to you, but you should
at least be aware that it does not share the same level of security that UAC
authentication provides.

## How to build/run?
This project relies on another of my projects,
[wscoro](https://github.com/parkovski/wscoro). To build, you need to clone that
project in a sibling directory to this one. After that, you can install the
dependencies with vcpkg and build with CMake/Ninja.

Make sure your `VCPKG_ROOT` points to a valid location, and then do:

```powershell
...\wsudo> cmake --preset=x64 # Or arm64 if that's your platform.
...\wsudo> cmake --build build
```

This will produce three binaries in `build\bin`. From an elevated shell, run
`./TokenServer.exe install && net localgroup wsudoers <username> /add`. Then
log out and log in to refresh your groups.

Now you can run `wsudo whatever-you-want`. It will ask for your password, after
which you have a 5 minute window of no repeat password prompts. This window is
reset each time you run `wsudo`. After 5 minutes of inactivity your session
times out and you will have to enter your password again.

You can symlink to `wsudo.exe`, but the program itself (not the symlink) must
live in the same directory as `wsudo-shim.exe`. Some programs work without the
shim, but some don't, so the default is to use it always. Note that PowerShell
7, at least the store version, won't run as system with the shim so you will
need the `--no-shim` option to run it. I don't think there's a way around this
because it also can't be launched from a system cmd.

## How does it work?
There are three ways to create an elevated process:
1. Request elevation with UAC.
2. Be an executable signed by the Windows Publisher.
3. Be an elevated process.

The system will automatically start services elevated, but they have their own
environment, which is not very useful for command line purposes. However,
there's a trick - you can start a regular restricted process suspended in your
own session and notify the service, which uses `NtSetInformationProcess` to
change the remote process token to an elevated one before it starts.

I originally created a remote process in the service, but setting up the
environment is tricky and requires digging through undocumented parts of the
PEB. With this method, the system sets up all the inheritance correctly, and
we only need one undocumented call to elevate the process.

## What features are missing?
wsudo is coming along quickly, but some features are still missing. Here are
the big ones:
- Create some type of "sudoers" config file or registry key and enforce
    permissions.
- Improve error handling and write tests.

### Other ideas
- Options to set user and privileges. Logging in as another user without their
    password requires using `NtCreateToken` which is some dark magic, so this
    is a big maybe.
- PowerShell wrapper cmdlets.
- Integration with WSL sudo.
- Windows Hello authentication.

## Why the GPL?
I believe that security software should be open and auditable. If I went with
something like MIT, people could clone this and keep their changes to
themselves, which I don't want. That said, if you want to use part of this
project with GPL-incompatible software, that's probably ok with me - just ask.
