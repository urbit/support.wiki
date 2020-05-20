There are a few problems that could prevent your ship from communicating (`|hi`) with any other ship on the network

**1. **

Your ship may have been booted from an old binary. Check the version number a the beginning of the boot-message sequence, looks like `urbit 10.14`. Check this number against the version on the [install page](https://urbit.org/using/install/) to see if it's up to date.

If it's not up to date, you need to delete your old binary, install the latest one, and then boot your ship from that binary.

**2.**

You may have booted a ship with your keyfile twice in the same era. To fix this, you must perform a [personal breach](https://urbit.org/docs/tutorials/ship-troubleshooting/#personal-breach).

**3.**

Alternatively, your ship may not be receiving over-the-air updates. If this is the case, refer to [this guide](https://github.com/urbit/support/wiki/Stuck-flow-preventing-planets-from-receiving-OTAs).