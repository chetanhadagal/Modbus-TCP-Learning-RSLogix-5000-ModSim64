# Modbus TCP Learning — RSLogix 5000 & ModSim64

A hands-on learning project exploring **Modbus TCP** communication between an Allen-Bradley Logix PLC (programmed in **RSLogix 5000 / Studio 5000**) and **ModSim64**, a Windows-based Modbus slave simulator. The PLC acts as a **Modbus TCP client**, reading and writing holding registers on ModSim64 acting as the **Modbus TCP server**, using the native Modbus TCP instruction/AOI in Logix — no third-party gateway required.

This repo documents what Modbus TCP is, how the client/server exchange works, and what I learned wiring it up end to end in simulation.

## What it does

- **Modbus TCP client on the PLC** — a Logix routine uses the native Modbus TCP instruction to open a connection to ModSim64 and issue read/write requests
- **Holding register read** — polls a block of ModSim64 holding registers (4xxxx) on a timed interval and maps the values into PLC tags
- **Holding register write** — writes PLC tag values back out to specific ModSim64 registers so changes are visible live in the ModSim64 grid
- **ModSim64 as a virtual slave device** — stands in for a real Modbus TCP field device (e.g. a VFD, meter, or I/O module) without needing physical hardware
- **Live round-trip verification** — a value written from the PLC shows up in ModSim64, and a value edited manually in ModSim64 shows up back in the PLC tag on the next poll

## How it works

1. **ModSim64 is configured as a Modbus TCP server** on the engineering network, listening on the standard Modbus port (502), with a defined range of holding registers.
2. **The Logix Modbus TCP client instruction is configured** with ModSim64's IP address, unit/slave ID, and the target register addresses.
3. **On a timed/periodic task**, the PLC issues a **Read Holding Registers (FC 03)** request for the mapped register block.
4. **ModSim64 responds** with the current register values, which the instruction unpacks into PLC-side tags.
5. Separately, when a PLC tag changes (e.g. from an HMI or test logic), the PLC issues a **Write Single/Multiple Registers (FC 06 / FC 16)** request to push that value out to ModSim64.
6. **Communication status and error bits** from the instruction are monitored to confirm the connection stays healthy and to catch timeouts or a dropped connection to ModSim64.
7. Everything is verified **entirely in simulation** — no physical Modbus device is needed, since ModSim64 plays that role.

### Architecture

<table><tr><td><img width="1353" height="617" alt="Screenshot 2026-07-14 195443" src="https://github.com/user-attachments/assets/bdf9a353-ed1a-4e85-b9ed-1dab0910c4c2" /><td/></tr></table>

### Modbus TCP frame structure

<table><tr><td><img width="1256" height="628" alt="Screenshot 2026-07-14 195418" src="https://github.com/user-attachments/assets/f4244f4a-8feb-4536-bfc8-537abb951535" /><td/></tr></table>

### Read / write exchange

<table><tr><td> <img width="1214" height="625" alt="Screenshot 2026-07-14 195356" src="https://github.com/user-attachments/assets/f5218595-2996-456f-92d4-c07a035eae2f" /><td/></tr></table>

## Screenshots

<table><tr><td><img width="1365" height="721" alt="Screenshot 2026-07-14 104553" src="https://github.com/user-attachments/assets/78f89226-ec8e-423f-8515-3f434d835918" />
<td/><td><img width="1365" height="720" alt="Screenshot 2026-07-14 110352" src="https://github.com/user-attachments/assets/18182627-dfa6-4a01-a2de-eaa5d6b30087" /> <td/></tr></table>

<table><tr><td><img width="1365" height="721" alt="Screenshot 2026-07-14 110736" src="https://github.com/user-attachments/assets/7cbec40a-b525-42f0-8980-f4f2374db8b6" />
<td/><td><img width="1365" height="721" alt="Screenshot 2026-07-14 110836" src="https://github.com/user-attachments/assets/39386fef-8688-4cef-985e-0647461bf31f" /><td/></tr></table>

<table><tr><td><img width="1365" height="722" alt="Screenshot 2026-07-14 110923" src="https://github.com/user-attachments/assets/26b0e0fc-d3ea-4930-a81b-3510dbffbd5d" />
<td/><td><img width="1365" height="720" alt="Screenshot 2026-07-14 111155" src="https://github.com/user-attachments/assets/802f57e4-42e1-42c0-9350-2138b37e8b38" /><td/></tr></table>

<table><tr><td><img width="1365" height="720" alt="Screenshot 2026-07-14 111246" src="https://github.com/user-attachments/assets/92387d02-5837-4511-ab1d-19dbe21f92c1" />
<td/><td><img width="1365" height="719" alt="Screenshot 2026-07-14 111457" src="https://github.com/user-attachments/assets/273d148b-1332-4625-ae23-d5932ce4cb98" /><td/></tr></table>

## Tech

- **RSLogix 5000 / Studio 5000** — PLC programming environment
- **Allen-Bradley Logix PLC** (ControlLogix / CompactLogix, or emulated via **Studio 5000 Logix Emulate**)
- **Native Modbus TCP instruction/AOI** in Logix — no ProSoft or Ethernet/IP-to-Modbus gateway used
- **ModSim64** — Modbus TCP/RTU slave simulator, standing in for a real field device
- Standard Ethernet network between the engineering PC, PLC (or emulator), and ModSim64

## Run it

1. Install and open **ModSim64**; configure it as a **Modbus TCP server**, set the listening port to `502`, and define a block of holding registers with starting address and length.
2. Note ModSim64's IP address (or use `localhost`/loopback if running the PLC via **Logix Emulate** on the same PC).
3. Open the project in **RSLogix 5000 / Studio 5000** and configure the Modbus TCP client instruction with ModSim64's IP, unit ID, register addresses, and poll rate.
4. Download the program to the PLC (or start **Logix Emulate**) and set it to **RUN**.
5. Watch the PLC tags update from ModSim64's register values, then change a PLC tag and confirm it appears in the ModSim64 grid.
6. Force a disconnect (stop ModSim64 or unplug the network) to observe how the instruction reports communication faults.

## What I learned

- **Modbus TCP strips out the CRC that RTU needs** — since TCP itself guarantees delivery, the frame is just the MBAP header plus the function code and data, which makes the protocol simpler to reason about than Modbus RTU.
- **The Transaction ID is what ties a reply to its request** — useful once you start reading raw traffic in Wireshark, since a client can have more than one outstanding request.
- **Register addressing off-by-one errors are a common trap** — the 4xxxx numbering convention (e.g. 40001) is one-based for humans, but the address field on the wire is zero-based, so mapping ModSim64's displayed register numbers to the instruction's address field takes care.
- **Native Modbus TCP in Logix removes the need for a gateway** — for simple read/write polling to a single device, the built-in instruction is enough; a gateway or third-party module only earns its keep with more complex or high-volume traffic.
- **Simulating the far end removes hardware as a variable** — using ModSim64 instead of a real device made it much faster to isolate whether an issue was in the PLC logic, the network, or the addressing, before ever touching real I/O.

## Next steps

- Capture and annotate a live Wireshark trace of the read/write exchange
- Add fault/timeout handling logic on the PLC side (retry, connection-loss alarm)
- Compare native Modbus TCP instruction performance against a gateway-based approach
- Scale up to multiple ModSim64 register blocks representing several simulated devices
- Move from Logix Emulate to a physical PLC on the same Modbus TCP setup

## Author

Add your name and links here.

## License


MIT
