# Capturing traces

Typically you'll use [ngrep](http://ngrep.sourceforge.net/) to capture packets. You'll need to ensure the correct interface & ports are chosen, and then 

    sudo ngrep -texd en0 port 7777 -O useful-name-0the0hash0.pcap &
    swift --debug --progress --tracker server:7777 --hash 0the0hash0 -o /tmp/
    sudo kill ngrep

You can use [wireshark](https://www.wireshark.org) to view these traces at your leisure.

# Adding traces

Clone the wiki repo, add any traces you're interested to the `/traces/` directory and push. There's no way to view the directory listing directly, so add a note here.

If you have traces from multiple endpoints (e.g. several peers) you can merge these together using either `tcpslice *.pcap -w full.pcap`, which is available in FreeBSD ports, or `mergecap -w full.pcapng  *.pcap` which comes with wireshark.

Use the perl [pcap2erl](https://gist.github.com/dch/b4397d15ac3c20d84566) script to convert pcap format 
into an erlang array to include in tests or programmatic generation of traffic.

# Interesting traces

- [simple trace between two peers downloading a single hash](https://raw.githubusercontent.com/wiki/skunkwerks/swirl/traces/c89800bfc82ed01ed6e3bfd5408c51274491f7d4.pcap) and in [erlang format](https://raw.githubusercontent.com/wiki/skunkwerks/swirl/traces/c89800bfc82ed01ed6e3bfd5408c51274491f7d4.erl)
