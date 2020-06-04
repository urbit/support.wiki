<DRAFT>

First, `ctrl-z` to kill the ship's process, and remove the "patryl-tanlen" folder it created (unless you made progress!)

then, two things to try:
- does simply trying to boot again work? maybe was a fluke.
- if not, does curl-ing that url work?

Should create the folder,but even if not:

try appending "-B urbit-v0.10.4.pill" to your boot command, to make it use the file that you showed


For future reference, because starting in about 3 weeks there will be a stream of people who will be confused as to why they can't run Urbit even though they upgraded to WSL2:

Just because Windows upgraded from WSL1 to WSL2 doesn't mean your distro upgraded from WSL1 to WSL2.

In a windows console run:
wsl --list --verbose to discover the exact name of your distro to use in the next command
wsl --set-version <Distro> 2

And to avoid distros being created with the wrong version in the future:
wsl --set-default-version 2