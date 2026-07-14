# Modbus TCP Learning — RSLogix 5000 & ModSim64

[#modbus-tcp-learning--rslogix-5000--modsim64](#modbus-tcp-learning--rslogix-5000--modsim64)

A hands-on learning project exploring **Modbus TCP** communication between an Allen-Bradley Logix PLC (programmed in **RSLogix 5000 / Studio 5000**) and **ModSim64**, a Windows-based Modbus slave simulator. The PLC acts as a **Modbus TCP client**, reading and writing holding registers on ModSim64 acting as the **Modbus TCP server**, using the native Modbus TCP instruction/AOI in Logix — no third-party gateway required.

This repo documents what Modbus TCP is, how the client/server exchange works, and what I learned wiring it up end to end in simulation.

## What it does

[#what-it-does](#what-it-does)

- **Modbus TCP client on the PLC** — a Logix routine uses the native Modbus TCP instruction to open a connection to ModSim64 and issue read/write requests
- **Holding register read** — polls a block of ModSim64 holding registers (4xxxx) on a timed interval and maps the values into PLC tags
- **Holding register write** — writes PLC tag values back out to specific ModSim64 registers so changes are visible live in the ModSim64 grid
- **ModSim64 as a virtual slave device** — stands in for a real Modbus TCP field device (e.g. a VFD, meter, or I/O module) without needing physical hardware
- **Live round-trip verification** — a value written from the PLC shows up in ModSim64, and a value edited manually in ModSim64 shows up back in the PLC tag on the next poll

## How it works

[#how-it-works](#how-it-works)

1. **ModSim64 is configured as a Modbus TCP server** on the engineering network, listening on the standard Modbus port (502), with a defined range of holding registers.
2. **The Logix Modbus TCP client instruction is configured** with ModSim64's IP address, unit/slave ID, and the target register addresses.
3. **On a timed/periodic task**, the PLC issues a **Read Holding Registers (FC 03)** request for the mapped register block.
4. **ModSim64 responds** with the current register values, which the instruction unpacks into PLC-side tags.
5. Separately, when a PLC tag changes (e.g. from an HMI or test logic), the PLC issues a **Write Single/Multiple Registers (FC 06 / FC 16)** request to push that value out to ModSim64.
6. **Communication status and error bits** from the instruction are monitored to confirm the connection stays healthy and to catch timeouts or a dropped connection to ModSim64.
7. Everything is verified **entirely in simulation** — no physical Modbus device is needed, since ModSim64 plays that role.

### Architecture

[#architecture](#architecture)

![Modbus TCP architecture: RSLogix 5000 engineering PC, Logix PLC as Modbus TCP client, ModSim64 as Modbus TCP server, connected over Ethernet](images/architecture.svg)

### Modbus TCP frame structure

[#modbus-tcp-frame-structure](#modbus-tcp-frame-structure)

![Modbus TCP frame structure: MBAP header (Transaction ID, Protocol ID, Length, Unit ID) followed by the PDU (Function Code, Address, Quantity/Value)](images/modbus_frame.svg)

### Read / write exchange

[#read--write-exchange](#read--write-exchange)

![Sequence diagram of the PLC reading and writing holding registers to and from ModSim64](images/data_flow.svg)

## Screenshots

[#screenshots](#screenshots)

> Add your own screenshots here as you go — this is what makes the repo useful to others learning the same setup.

| RSLogix 5000 tag monitor | ModSim64 register grid |
| --- | --- |
| _(add screenshot: `images/rslogix_tags.png`)_ | _(add screenshot: `images/modsim64_registers.png`)_ |

| Modbus TCP instruction / AOI config | Connection status / diagnostics |
| --- | --- |
| _(add screenshot: `images/modbus_instruction_config.png`)_ | _(add screenshot: `images/comm_status.png`)_ |

## Tech

[#tech](#tech)

- **RSLogix 5000 / Studio 5000** — PLC programming environment
- **Allen-Bradley Logix PLC** (ControlLogix / CompactLogix, or emulated via **Studio 5000 Logix Emulate**)
- **Native Modbus TCP instruction/AOI** in Logix — no ProSoft or Ethernet/IP-to-Modbus gateway used
- **ModSim64** — Modbus TCP/RTU slave simulator, standing in for a real field device
- Standard Ethernet network between the engineering PC, PLC (or emulator), and ModSim64

## Run it

[#run-it](#run-it)

1. Install and open **ModSim64**; configure it as a **Modbus TCP server**, set the listening port to `502`, and define a block of holding registers with starting address and length.
2. Note ModSim64's IP address (or use `localhost`/loopback if running the PLC via **Logix Emulate** on the same PC).
3. Open the project in **RSLogix 5000 / Studio 5000** and configure the Modbus TCP client instruction with ModSim64's IP, unit ID, register addresses, and poll rate.
4. Download the program to the PLC (or start **Logix Emulate**) and set it to **RUN**.
5. Watch the PLC tags update from ModSim64's register values, then change a PLC tag and confirm it appears in the ModSim64 grid.
6. Force a disconnect (stop ModSim64 or unplug the network) to observe how the instruction reports communication faults.

## What I learned

[#what-i-learned](#what-i-learned)

- **Modbus TCP strips out the CRC that RTU needs** — since TCP itself guarantees delivery, the frame is just the MBAP header plus the function code and data, which makes the protocol simpler to reason about than Modbus RTU.
- **The Transaction ID is what ties a reply to its request** — useful once you start reading raw traffic in Wireshark, since a client can have more than one outstanding request.
- **Register addressing off-by-one errors are a common trap** — the 4xxxx numbering convention (e.g. 40001) is one-based for humans, but the address field on the wire is zero-based, so mapping ModSim64's displayed register numbers to the instruction's address field takes care.
- **Native Modbus TCP in Logix removes the need for a gateway** — for simple read/write polling to a single device, the built-in instruction is enough; a gateway or third-party module only earns its keep with more complex or high-volume traffic.
- **Simulating the far end removes hardware as a variable** — using ModSim64 instead of a real device made it much faster to isolate whether an issue was in the PLC logic, the network, or the addressing, before ever touching real I/O.

## Next steps

[#next-steps](#next-steps)

- Capture and annotate a live Wireshark trace of the read/write exchange
- Add fault/timeout handling logic on the PLC side (retry, connection-loss alarm)
- Compare native Modbus TCP instruction performance against a gateway-based approach
- Scale up to multiple ModSim64 register blocks representing several simulated devices
- Move from Logix Emulate to a physical PLC on the same Modbus TCP setup

## Author

[#author](#author)

Add your name and links here.

## License

[#license](#license)

MIT
