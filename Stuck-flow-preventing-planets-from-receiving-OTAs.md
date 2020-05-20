**Problem**

A planet is not receiving OTAs, and subscriptions are failing.

**Solution**

(As general practice, to check if you have the proper OTAs, use `+trouble`, and compare the hash to the latest post on the [urbit-dev](https://groups.google.com/a/urbit.org/forum/#!forum/dev) group.)

**1. **

First, try this sequence of commands in the Dojo, entered individually.

```
|wipe-ford 100
|keep-ford 1 1
|keep-ford 2.048 64
:goad %force
```

**2. **

If the above does not work, perform a [personal breach](https://urbit.org/docs/tutorials/ship-troubleshooting/#personal-breach).

**3.**

If a personal breach does not work, try to sync from another star. Enter these commands into the Dojo individually.

```
|unsync %base ~litzod %kids
|cancel
```

Run `|cancel` repeatedly until cue-length=0. Then:

```
|sync %base ~marzod %kids)
```

After the last command is run, it should say that the sync is activated/beginning, and then download everything, which could take a little while, and then the merge should succeed. After this, running `+trouble` will give you a base-hash ending in `65gau`.
