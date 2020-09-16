Check `+trouble` and compare the hashes to the latest hash on urbit-dev

If out of date, check if you can talk to your sponsor ship.

```
|hi (sein:title our now our) 
```

If you do not get a hi successful message back, you are unable to communicate with your sponsor and will need to determine if it is online or not.

If you are able to talk to your sponsor, you may try to kick off a manual merge in order to jump start your ota.

```
|merge %home (sein:title our now our) %kids
```

Or if you already have Ford Fusion

```
|ota (sein:title our now our) %kids
```

You can check the progress of your OTA by turning on Ames debug messages.

```
|ames-verb %rcv
```
will turn on pretty printing of all received Ames packets.
```
|ames-sift (sein:title our now our)
```
will filter the output to only display messages received from your sponsor. While an OTA is in progress, you ought to be receiving numerous packets per second. If this ceases for a length of time, your sponsor may be down or you may have a [stuck flow](https://github.com/urbit/support/wiki/Stuck-flow-preventing-planets-from-receiving-OTAs).