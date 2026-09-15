The goal is to make a basic Bitcoin client capable of connecting to nodes, completing handshakes, and asking for peer addresses.

# Steps
### Connect to the network
Open a TCP socket to `seed.bitcoin.sipa.be`, not a raw IP.

### Perform the handshake
Basic sequence:
1. Send version
2. Receive version and verack
3. Send verack to complete the handshake

### Handle connection stability
The client should:
- Reply to `ping` with `pong`
- Send a `getaddr` message to request peers
- Receive and handle `addr` messages

### Print all communication
Print every message sent and received by the client.