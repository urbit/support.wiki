If you run into an `allocate: reclaim: memo cache: empty` message followed by a `bail` crash, that means that an individual event ran out of memory. This may be an issue with a notebook or a chat taking up too much memory.

1. Restart your ship. If you are able to type before the error, run `|verb` to turn on event tracing.
2. Wait for the problem to occur again, and then look for event traces that reference lines to a notebook or a chat. If something like `~sampel-palnet/coolchat` appears a few times, that means that it's trying to join that chat before crashing.
3. Press `ctrl-x` to toggle into the chat prompt, and then leave the chat or notebook using `;leave ~sampel-palnet/coolchat`. Then rejoin with `;join ~sampel-palnet/coolchat`.