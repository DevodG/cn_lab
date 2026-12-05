# Computer Networks Lab (`cn_lab`)

A collection of Computer Networks lab programs implemented in C and Python, covering error detection, congestion control, and socket-based file transfer.

## Repository Structure

```text
.
├── CRC.c
├── leaky_bucket.c
├── TCP_FILE_TRANSFER/
│   ├── TCP_SERVER.py
│   ├── tcp_client.py
│   ├── sample.txt
│   └── received.txt
├── UDP_FILE_TRANSFER/
│   ├── udp_server.py
│   ├── udp_client.py
│   ├── sample.txt
│   └── received.txt
└── output/
```

## Programs

### 1. Cyclic Redundancy Check (`CRC.c`)
Implements CRC encoding and error detection at the receiver using a user-supplied binary data string and generating polynomial.

**Compile & Run:**
```bash
gcc CRC.c -o output/CRC
./output/CRC
```

### 2. Leaky Bucket Algorithm (`leaky_bucket.c`)
Simulates traffic shaping and congestion control using the leaky bucket algorithm with configurable output rate and bucket size across 10 randomly sized packets.

**Compile & Run:**
```bash
gcc leaky_bucket.c -o output/leaky_bucket
./output/leaky_bucket
```

### 3. TCP File Transfer (`TCP_FILE_TRANSFER/`)
Client-server file transfer over TCP (`127.0.0.1:12530`). The client sends a file name and its contents to the server, which writes the received data to `received.txt`.

**Run:**
```bash
# Terminal 1 (Server)
cd TCP_FILE_TRANSFER
python3 TCP_SERVER.py

# Terminal 2 (Client)
cd TCP_FILE_TRANSFER
python3 tcp_client.py
```

### 4. UDP File Transfer (`UDP_FILE_TRANSFER/`)
Client-server file transfer over UDP (`127.0.0.1:12000`). The client requests a file name from the server, and if found, saves the returned contents (up to 2048 bytes) to `received.txt`.

**Run:**
```bash
# Terminal 1 (Server)
cd UDP_FILE_TRANSFER
python3 udp_server.py

# Terminal 2 (Client)
cd UDP_FILE_TRANSFER
python3 udp_client.py
```
