# Overview

```erlang
 UDP_Ports = fun() -> hd(lists:flatten(lists:map(fun(P)->
  I = erlang:port_info(P),
  case proplists:get_value(name, I) of
    "udp_inet" -> proplists:get_value(connected, I);
    _ -> [] end end ,
  erlang:ports()))) end.
```

