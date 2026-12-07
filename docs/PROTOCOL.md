# MCPX Encode Processor (EP) Protocol Contract

`symphony_ep_rom.h` implements the resident supervisor and DMA/heap service kernel expected by Original Xbox DirectSound titles in EP Program RAM (`P:0x0000..0x02FF`).

## 1. EP P-RAM Memory Map

| Address Range | Size (Words) | Segment | Purpose |
| :--- | :---: | :--- | :--- |
| `P:0x0000` | 1 | `SYMPHONY_EP_SEG1` | Hardware reset vector (`bra p:$0008`). |
| `P:0x0001..0x0007` | 7 | `SYMPHONY_EP_SEG1` | Executive Status Mailbox (polled by guest DirectSound). |
| `P:0x0008..0x005B` | 84 | `SYMPHONY_EP_SEG1` | Cold-boot init, subframe supervisor loop, modulo-6 block counter, and cycle delta timer. |
| `P:0x005C..0x00C7` | 108 | `SYMPHONY_EP_SEG1` | Zero/NOP padding. |
| `P:0x00C8..0x017F` | 184 | *(Guest-Owned)* | **Preserved gap** for guest scratch bootstrap descriptor tables (`P:0x0100+`). Emulators must NOT overwrite this range on warm reset. |
| `P:0x0180..0x02FF` | 384 | `SYMPHONY_EP_SEG2` | Resident DMA & Dynamic Scratch Heap Service Kernel (`jsr p:$0180`). |

## 2. Executive Status Mailbox (`P:0x0001..0x0007`)

| Address | Field | Behavior |
| :--- | :--- | :--- |
| `P:0x0001` | Modulo-6 Block Index | Incremented each subframe (`0..5`, wrapping to `0`). `Cmd 0x0A` runs on block `0`. |
| `P:0x0002` | Overlay #1 Cold-Start Flag | Initialized to `1` on boot; cleared to `0` after first subframe wakeup. |
| `P:0x0003` | Overlays #2–#4 Cold-Start Flag | Initialized to `1` on boot; cleared to `0` after first subframe wakeup. |
| `P:0x0004` | Subframe Cycle Delta | Elapsed `X:$FFFFB3` hardware timer ticks for the last subframe. |
| `P:0x0005` | Subframe Start Timestamp | Snapshot of `X:$FFFFB3` taken on subframe wakeup. |
| `P:0x0006` | Watchdog Signature | Constant `0xCCCCCC` (`OK`). Guest DirectSound polls this to verify the EP is alive. |
| `P:0x0007` | Frame Heartbeat Counter | Monotonically incremented each subframe loop iteration. |

## 3. Service Kernel Gateway (`P:0x0180`)

Called via `jsr p:$0180` with Command ID in `A1` (`0x00..0x19`). Descriptor table base is `P:0x0100` (`R2 = 0x0100 + 2 * CmdID`).

| Command ID | Handler | Summary |
| :---: | :--- | :--- |
| `0x00` | Init Heap & DMA Hardware | Copies scratch heap bounds from `P:0x0122..0x0123`, clears `P:0x0122..0x013F`, and resets EP DMA registers. |
| `0x01..0x06` | Overlay Loads (Stubbed) | Immediately returns `A = 0` (success) without fetching proprietary AC-3 encoder overlays from Scratch RAM. |
| `0x07` | Read 256 PCM Samples | Computes ping-pong channel offset via `P:0x0116` and launches Scratch -> X-RAM DMA. |
| `0x08` | Output FIFO 1 (Downmix) | Builds and launches 16-bit FIFO 1 descriptor. |
| `0x09` | Output FIFO 0 (AC-3 Stream) | Builds and launches FIFO 0 descriptor. |
| `0x0A` | Read Config Struct | DMAs up to `0x20` words from Scratch RAM into `X:0x0BC0` (`ep.x[0x0BC0] == 0x18` indicates active 5.1 / AC-3 configuration). |
| `0x0B` | Toggle Ping-Pong Bank | Toggles bit 8 of `P:0x0116` (`bchg #8, x0`). |
| `0x0C` | Zero-Pad Output FIFO 0 | Launches zero-fill descriptor on FIFO 0. |
| `0x0D` | Auxiliary Output FIFO Write | Launches auxiliary FIFO 0 write descriptor. |
| `0x0E..0x0F` | Meter Mailbox Copies | Copies 4 (`P:0x01AB`) or 12 (`P:0x01AF`) meter words from X-RAM into P-RAM. |
| `0x11..0x19` | Dynamic Scratch Heap Manager | Dispatches `B = 1..6` through jump table `P:0x01F2..0x01F7` (Read/Write X, Y, P) or allocates from `P:0x019E..0x019F` (`A = 4` on OOM). |