# TCP / UDP Socket Lab

Client and server implementations over both TCP and UDP in Python, written for a networking course at SAIT, with packet captures from each so the two transport models can be compared on the wire.

## What's here

| File | What it is |
|---|---|
| `tcpserver.py` / `tcpclient.py` | Connection-oriented client and server over TCP sockets |
| `udpserver.py` / `udpclient.py` | Connectionless client and server over UDP sockets |
| `tcp.pcapng` | Wireshark capture of a TCP session, handshake and teardown included |
| `udpcapture.pcapng` | Wireshark capture of the UDP exchange |

## The point of the exercise

Writing both versions of the same application makes the difference between the two protocols concrete rather than theoretical. TCP establishes a connection before any data moves and tears it down afterwards; UDP just sends.

The captures show that directly: the three-way handshake and the FIN exchange are visible in `tcp.pcapng` and simply absent from the UDP capture.

## Running it

Requires Python 3, no external packages.

```bash
python tcpserver.py      # in one terminal
python tcpclient.py      # in another
```

Same pattern for the UDP pair. Open the `.pcapng` files in Wireshark to see the traffic each pair produces.
