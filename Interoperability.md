There is only 1 other known implementation of the draft PPSP protocol, embedded in the [tribler](http://tribler.org/) peer-to-peer suite. The [official swift source](http://svn.tribler.org/libswift/) doesn't support FreeBSD 10 directly, so there's a [maintained fork](https://github.com/skunkwerks/tribler) which does, off the `ppsp-08` branch.

Here's how to run an end-to-end test using the swift binary:

- packets are captured using ngrep, which supports the usual tcpdump style format
- this can be imported directly into wireshark and other tools

```shell
# start packet capturing via ngrep
sudo ngrep -xTtd lo0 -O /tmp/pcap.log port 7777
# start the server first
swift --file chairman_meow.png -l 0.0.0.0:7777  --debug &> /tmp/server.log
swift --tracker 127.0.0.1:7777 --hash 66a10862baeebdff8462e745a2de18cf9ce11ae5 --debug &> /tmp/client.log
```
Swirl is not yet ready to replace the swift binary, but that's the plan.

The latest swift binary is usually running at `wintermute.skunkwerks.at:7777` and serves up the chairman in double-quick time:

```shell
swift --tracker wintermute.skunkwerks.at:7777 --hash 66a10862baeebdff8462e745a2de18cf9ce11ae5 --debug
```
