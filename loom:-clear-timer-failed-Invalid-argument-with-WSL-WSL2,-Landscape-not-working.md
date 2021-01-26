When booting a ship using WSL/WSL2, you may see the following message displayed repeatedly in dojo:
```
loom: clear timer failed Invalid argument
```
in addition, Landscape will not load.

This is an error specific to WSL (which does not work with Urbit), but can still appear even after upgrading to WSL2 if you already had a Linux distro installed under WSL. You will need to update the distro installed under WSL to work with WSL2 to resolve this issue.

To fix this, run the following in a Windows console:

`wsl --list --verbose` to discover the exact name of your distro to use in the next command

`wsl --set-version <Distro> 2`

And to avoid distros being created with the wrong version in the future:
`wsl --set-default-version 2`


https://github.com/urbit/urbit/issues/3982