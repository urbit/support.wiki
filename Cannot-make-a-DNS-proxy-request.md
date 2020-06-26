A common way to use Urbit is to access your ship (and the Urbit web interface) through DNS, by typing `sampel-palnet.arvo.network` into your browser's  The guide to doing so be found [here](https://urbit.org/using/operations/using-your-ship/).

If, after following that guide, cannot access your ship via DNS, it may because your ship isn't running on port 80. To see what's using port 80, run `sudo lsof -i:80` in your terminal. If these processes aren't essential. end them with a command like `kill <pid>`, and then restart your Urbit.

If that still doesn't work, close your Urbit process and then bind your Urbit binary to port 80. How you do this depends on your operating system. For Linux, use `setcap`. On Ubuntu, the command would be:

```
sudo apt-get install libcap2-bin
sudo setcap 'cap_net_bind_service=+ep' /path/to/urbit
```

If this still fails, it likely means that your ISP is blocking port 80. You either need to find a way around this block (such as calling your ISP) or access landscape directly by typing your ship's IP address into your browser.