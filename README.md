# ColdRPC

**ColdRPC** is an embeddable library in the C language that implements the RPC protocol.

## Implementation Features

- **Pure C (ISO C99)** - high degree of portability between any architectures, processors, and compilers.
- **No dynamic memory (Zero-allocation)** - deterministic behavior, protection against leaks and fragmentation. Suitable for hard real-time tasks.
- **"Context" pattern (Context Object)** - support for multiple independent and concurrent library instances in one application.
- **Event-driven architecture (Callbacks)** - loose coupling of modules through function pointers. Easy integration into RTOS, asynchronous systems, and interrupt handlers (ISR).

## Architectural Technology Stack

| Task                       | Technology                                   | Purpose                                                                     |
| -------------------------- | -------------------------------------------- | --------------------------------------------------------------------------- |
| **Serialization**          | **Nanopb**                                   | packing data structures into a compact format                               |
| **Framing**                | **COBS** (Consistent Overhead Byte Stuffing) | extracting packet boundaries from a data stream                             |
| **Data integrity control** | **CRC16-CCITT** (table-based method)         | protection against corruption and data loss on the physical line            |
| **Dispatch**               | **Header** (8 bytes)                         | addressing, procedure calls, idempotency of repeated calls, message typing. |

## Frame Anatomy

Before framing and transmission to the interface, the packet in memory has a strictly fixed header and CRC structure:

```
┌─────────────────────────────────────── HEADER (8B) ───────────────────────────────────────────┐┌───── DATA ─────┐┌── END ──┐
│ TYPE (1B) │ PACKET_ID (1B) │ SRC_ADR (1B) │ DST_ADR (1B) │ COMMAND_ID (2B) │ PAYLOAD_LEN (2B) ││ Nanopb Payload ││  CRC16  │
└───────────┴────────────────┴──────────────┴──────────────┴─────────────────┴──────────────────┘└────────────────┘└─────────┘
```

1. **`TYPE` (1 byte)**:
   
   1. `0x01` - REQUEST,
   2. `0x02` - RESPONSE,
   3. `0x03` - ASYNC_EVENT (streaming data/events),
   4. `0x04` - RESPONSE_ERROR (response with an error).

2. **`PACKET_ID` (1 byte)**: Frame identifier. Protection against duplicates on repeated requests (idempotency).

3. **`SRC_ADR` (1 byte)**: Sender address

4. **`DST_ADR` (1 byte)**: Receiver address

5. **`COMMAND_ID` (2 bytes)**: ID of the called RPC function or data stream type for the `switch-case` dispatcher.

6. **`PAYLOAD_LEN` (2 bytes)**: Size of the Nanopb data. Protects the ARM9 from buffer overflow.

7. **`Nanopb Payload` (variable length)**: Binary Protobuf body (function arguments).

8. **`CRC16` (2 bytes)**: Checksum of the entire frame (Header + Data).

**The operation of the dispatcher does not depend on the byte order of the system. When transmitting data, network order (Big-Endian) is used with automatic conversion to the native order of the target platform.**

### Addressing

- `0x00` - **Master (client)**;
- `0x01` .. `0xFE` - **Slave (server)**. Physical or logical addresses of devices;
- `0xFF` - **Broadcast**. Broadcast packet intended for all devices on the bus (global reset or time synchronization command). During broadcast, devices accept the command but do not send a response, so as not to congest the line.

### Error Encoding (`TYPE` = RESPONSE_ERROR)

`Nanopb Payload` - contains the error code and a text description of the error.

All other fields correspond to the request.

### System Behavior on Failures and Error Handling

- **CRC16 error policy**: **Silent Drop**. The server discards the frame without a response and without returning an error to the client if the CRC does not match.
- **Client-side timeout handling policy**: The request initiator (client) starts a timer (for example, 50 ms). If the response has not arrived (the server discarded the packet due to CRC or hung), the client makes up to 3 retry attempts to send the request with the same `PACKET_ID`.
- **Server-side idempotency**: If the server sees a repeated packet with an already processed `PACKET_ID`, it does not execute the command again, but sends the previously cached response saved in memory.
- **Streaming (ASYNC_EVENT)**: Data from the server is sent without a request from the client. This can occur upon events or by timer, in order to receive information about changes in the server state in real time and not overload the data transmission channel with regular requests.


