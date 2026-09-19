# To-do
- Implement var_int before sending getaddr messages.

# Rules
- *Read bitcoin.cpp + db.cpp + dns.cpp as your behavior spec.*
- Build self-contained modules; if responsibilities are well distributed, there is no need for \ 
module A to know about module B. Write a .c/.h pair for each module and let Main glue them all together.

# Structs

# Modules
## Main
Responsible for gluing all modules together. It parses command line arguments and orchestrates the program by making \
modules communicate with each other through it. 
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