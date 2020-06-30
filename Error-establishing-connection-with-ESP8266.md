When configured to Basic I see the following in the console:

```
[hostByName] request IP for: mqtt.2030.ltsapis.goog
[hostByName] Host: mqtt.2030.ltsapis.goog IP: 
:ur 1
:del
:ref 1
BSSL:_connectSSL: start connection
BSSL:Connection *will* fail, no authentication method is setup
BSSL:_wait_for_handshake: failed
BSSL:Couldn't connect. Error = 'Unknown error code.'
```

With all SSL chipers are enabled I get the following error:

```
FATAL ERROR: BSSL stack overflow

User exception (panic/abort/assert)
Abort called

>>>stack>>>
<<<stack<<<
```

To fix this error you must:

1. You need to enable all ciphers to connect

>  To enable all ciphers in Arduino go to Tools -> SSL Support -> All SSL Ciphers 

2. You need to modify the memory allocated to BearSSL




