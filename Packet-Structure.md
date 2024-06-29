## Packets

### Sending a packet

If you haven't already, you should use the sample project that is linked to on the home page of the wiki, since it handles receiving and sending packets for you.

### What the raw packet data looks like
```json
{
    "cmd": "pmsg",
    "val": {
        "username": "Mist§47dfab32e2",
        "client": {
            "system": "originOS",
            "version": "v5.0.7"
        },
        "target": "ed0cf7e1e6c4fb62b4a1a1156c000372",
        "payload": "Hello world"
    },
    "id": "(username to send the packet to)"
}
```

### Receiving a packet

```json
{
    "cmd": "pmsg",
    "val": {
        "client": {
            "system": "()",
            "version": ""
        },
        "target": "",
        "payload": ""
    },
    "origin": {
        "id": "(connection id)",
        "username": "(username that sent you this packet)",
        "uuid": "(connection uuid)"
    },
    "rooms": "roturTW"
}
```