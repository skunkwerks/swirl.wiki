## list all open UDP ports

```erlang
 UDP_Ports = fun() -> hd(lists:flatten(lists:map(fun(P)->
  I = erlang:port_info(P),
  case proplists:get_value(name, I) of
    "udp_inet" -> proplists:get_value(connected, I);
    _ -> [] end end ,
  erlang:ports()))) end.
```

## get the process managing port 123

```erlang
{ok, Pid} = peer_worker:where_is(123).
```