**Problem**

When a chat page is loaded in Landscape, the web interface, all of the messages that get loaded for each channel are old, and messages from between the time of the last reload and the latest reload are not loaded at all.

**Solution**

You may be running an old version of the web interface, and perhaps the backend, too.

1. To check if your version is old, run both `.^(@uv %cz /=base=/app/chat)` and `.^(@uv %cz /=home=/app/chat)`, in the Dojo and check if the results match. If they match, skip to 3. If not, continue to 2.

2. Run `|merge %home our %base` in the Dojo. Then try the above step again to see if the hashes now match.

3. If you've done the above and it made the hashes match, or the hashes matched in the first place, and the sidebar still looks like this, you should try a `:goad %force` in the Dojo, and then try reloading your web interface.

4. If the previous step has failed to fix the issue, try these sequence of commands separately in the Dojo to recompile your entire system:

```
|reload %z
|reload %g
|reload %f
|wipe-ford 100
|keep-ford 1 1
|keep-ford 2.048 64
:goad %force
```

Some of these might take a little while to run, especially on a slower machine, but should work as a silver bullet for bringing updating your versions.