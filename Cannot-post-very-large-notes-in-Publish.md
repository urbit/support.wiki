When attempting to post a very large note in Publish, you may encounter something like the following error:

```
allocate: reclaim: half of 37 entries
allocate: reclaim: half of 18 entries
allocate: reclaim: half of 9 entries
allocate: reclaim: half of 4 entries
allocate: reclaim: half of 2 entries
allocate: reclaim: half of 1 entries
allocate: reclaim: memo cache: empty

bail: meme
bailing out
Abort trap: 6 (core dumped)
```

The solution right now is to not post very long notes, see https://github.com/urbit/urbit/issues/2132