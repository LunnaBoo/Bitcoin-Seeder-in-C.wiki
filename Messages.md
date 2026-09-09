The message wrapper
Every message also gets a header before the payload (protocol.h:26):
4 bytes   magic          (mainnet: 0xF9BEB4D9, LE)
12 bytes  command        ("version\0\0\0\0\0", zero-padded)
4 bytes   payload size
4 bytes   checksum       = first 4 bytes of SHA256(SHA256(payload))
The whole send path is: build payload bytes → compute double-SHA256 → prepend header → send().
So "hand-written wire serialization" means
Instead of the 1300-line C++ template framework (serialize.h), you write small explicit functions like:
void ser_u32(buf *b, uint32_t v);          /* write 4 LE bytes */
void ser_u64(buf *b, uint64_t v);          /* write 8 LE bytes */
void ser_varstr(buf *b, const char *s);    /* varint len + bytes */
void ser_version(buf *b, const version_msg *m);  /* compose the above */
bool deser_version(buf *b, version_msg *m);      /* reverse */
Each of the ~6 message types (version, verack, getaddr, addr) gets one writer and one reader. That's the ~200 lines I mentioned replacing the 1300-line framework — and yes, getting every field's order, width, and byte-order exactly right is the whole job.
Two directions to remember
- Serialize = struct → bytes (the crawler building version/getaddr, or saving dnsseed.dat to disk).
- Deserialize = bytes → struct (parsing the incoming version/addr, or loading dnsseed.dat at startup).
Same format, opposite direction. The disk persistence (dnsseed.dat) uses the same machinery, just with a disk flag (SER_DISK) that adds a version byte so old files stay loadable.