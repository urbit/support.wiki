Check your version by looking at the base hash by running `.^(@uv %cz /=home=/app). Compare the result to the latest version announcement in the [urbit-dev](https://groups.google.com/a/urbit.org/forum/#!forum/dev) Google group. If the has differs, you haven't receive the latest OTA, and you need to [troubleshoot connectivity problems](TODO).

If your Urbit is up-to-date, run:

```
|wipe-ford 100
|keep-ford 1 1
|keep-ford 2.048 64
:goad %force
```