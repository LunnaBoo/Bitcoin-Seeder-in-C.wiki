# Rules
- *Read bitcoin.cpp + db.cpp + dns.cpp as your behavior spec.*
- Always pass arguments by reference (avoid local copies)

# Structs

# Backlog
## Parser
Main program parser.
## DNS server
The DNS server is UDP (dns.cpp:406). \
- Must reply only by its host name and explicitly refuse connections with different query names.
## Database (SQlite?)
## Crawler
Multiple threads searching for nodes. The crawler is a TCP client.
## Serialization
Messages must be serialized before being sent (you're sending bytes, not structs), and deserialized when received (you receive bytes, but you need structs).
## Logging
Need to keep the user up-to-date with what the program is doing