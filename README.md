# Low Latency 1G Ethernet

[![tests](https://github.com/devanandanj/low-latency-1g-ethernet/actions/workflows/tests.yml/badge.svg)](https://github.com/devanandanj/low-latency-1g-ethernet/actions/workflows/tests.yml)

GMII to UDP payload in 0 added cycles. Plus a MAC TX.

Front end of [hardware-orderbook](https://github.com/devanandanj/hardware-orderbook), an FPGA NASDAQ ITCH order book.

---

## Latency

| | |
|---|---|
| Logic, per payload byte | 0 cycles |
| Wire, before first payload byte | 400 ns |
| Frame verdict (`m_bad`) | 2 cycles after last byte |

![m_valid rises on the first payload byte, m_data matches gmii_rxd in the same cycle](docs/latency.png)

Speculative cut-through: bytes are forwarded before the CRC is known.
The consumer decides what `m_bad` means for bytes it has already used;
hardware-orderbook keeps them and flags its book as tainted.

Earlier revisions: 2 cycles at the MAC. Store-and-forward would add
176 ns on a 64-byte frame.

Hardware will add 1 cycle for the pin register.

## Architecture

```
gmii_rxd -> ethernet_rx -> ethernet_parser -> ipv4_parser -> udp_parser -> payload
s_data   -> ethernet_tx -> gmii_txd
```

GMII, 8-bit at 125 MHz. Top level: `rtl/eth_stack.sv`.

## Verification

59 tests, 7 suites.

SystemVerilog, cocotb 1.9.2, Verilator 5.020.

```bash
pip install cocotb==1.9.2
cd tb/eth_stack && make
```

## Hardware

Built inside [hardware-orderbook](https://github.com/devanandanj/hardware-orderbook). Both builds meet timing at 125 MHz.

- **ZedBoard** (Zynq XC7Z020, Vivado): runs on the board. The ARM core feeds
  frames in by DMA through an AXI-Stream to GMII adapter, so there is no PHY
  in the path. A full NASDAQ trading day (SPY, 260,752 messages) replays with
  every book snapshot matching the golden model. Frames with a bad FCS,
  injected on the board, are flagged as in simulation.
- **XUPV5** (Virtex-5 XC5VLX110T, ISE 14.7): wired to the board's
  Ethernet PHY. Not run on the board yet.

## Limits

- Not yet run with a real PHY (see Hardware).
- Bad frames are flagged, not blocked.
- No maximum-length or IP total length check.
- VLAN-tagged frames are dropped.

## License

BSD 3-Clause, see LICENSE.
