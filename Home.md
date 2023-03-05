Welcome to the spkg wiki!
### Backstory
This package manager was initially designed as a lightweight fully-customizable package manager to explore how package managers work.
After exploring LinuxFromScratch they have a section for package managers, because without one you’d have many obsolete files on your system needing cleaning out if you upgrade with any frequency, and would eventually need a full system reset.
I’m quite lazy in that doing such a large task is a bit too much even if done only once a year.

Other package managers seem to mystify this experience for me. A binary based package manager seems overkill as I’d be creating packages to only ever be used once (tho very useful for larger distros with many users not caring for a large degree of customization)
Source based distros such as gentoo have written their own language within ebuilds among having sort of ‘magic’ happening within the ebuilds causing newer readers to be unsure of what exactly is happening without deep diving and doing research into their system.

### Goals
My approach’s focus will be to use as little helper methods as possible while still making to build file easy to read.

The package manager itself should allow for most tasks to be done for the user without needing much maintenance or several options.

### Usage
`spkg -U` : updates the system to current versions

`spkg [package]` : installs package

`spkg -u` : uninstalls package

`spkg -—buildKernel` : installs a kernel based on either `/proc/config.gz` or an already existing `/usr/src/linux/.config` file and then reinstalls all installed kernel modules.