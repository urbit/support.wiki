Some UI elements may be present in Landscape, but not all of them. Loading may be faster if cached, but ultimately data shows up very slowly if ever.

For at least one user, this was fixed in `v1.0.20` by running the `|ames-wake` command:

urbit-os-v1.0.20

This release will be pushed to the network as an over-the-air update.

`%base` hash (use `.^(@uv %cz /=base=)` to check):

`0vr.v6l8h.ff979.hpr0m.uea2r.02fkf.26us8.or5j9.rgr57.6bgbi.9rbpn`

Release notes:

* Fix timer cancellation bug introduced in urbit-os-v1.0.19 which caused
timers to occasionally be cancelled inadvertently.
* Add |ames-wake to recover from the above.  If ships recently stopped
hearing some of your messages, run `|ames-wake`.  This command is safe,
fast, and idempotent.  If it says `stirring` is non-null, then it fixed
something; otherwise, it is a no-op.
...