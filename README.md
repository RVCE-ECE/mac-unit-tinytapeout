![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg)

# 8x4 MAC Unit (Tiny Tapeout, SKY130)

A multiply-accumulate (MAC) unit: an 8x4 array multiplier feeding a 16-bit accumulator. Each enabled clock cycle computes `operand_a[7:0] x operand_b[3:0]` and adds the 12-bit product into the accumulator. Fits a 1x1 Tiny Tapeout tile.

Top module: `tt_um_janane2802_mac_unit`

Authors: Sri Janane S V, Sneha Pandey, Shylashree N, RV College of Engineering

## How it works

- `mult_array.v`: combinational 8x4 array multiplier (AND-gate partial products reduced by adders), 12-bit product.
- `mac_accumulator.v`: 16-bit accumulator. `mac_enable` adds the product; `acc_clear` resets to 0 and wins if both are asserted together; `overflow` latches on carry-out past bit 15 until the next non-overflowing accumulation or a clear.
- `project.v`: top level. The 16-bit accumulator is shown on `uo_out[7:0]` one byte at a time, selected by `byte_select`.

## Pinout

| Pin | Signal |
|---|---|
| `ui_in[7:0]` | `operand_a[7:0]` |
| `uio[0]` | `mac_enable` (input) |
| `uio[1]` | `acc_clear` (input) |
| `uio[2]` | `overflow` (output) |
| `uio[3]` | `byte_select` (input): 0 = low byte, 1 = high byte |
| `uio[7:4]` | `operand_b[3:0]` |
| `uo_out[7:0]` | selected accumulator byte |

`operand_b` is 4 bits because a 1x1 tile does not have enough pins for an 8-bit second operand plus the control signals.

## How to test

1. Hold `rst_n` low for a few clock cycles, then release it.
2. Drive `operand_a` on `ui_in` and `operand_b` on `uio[7:4]`.
3. Pulse `mac_enable` high for one clock cycle to accumulate.
4. Read `uo_out` with `byte_select` = 0 (low byte), then 1 (high byte).
5. Pulse `acc_clear` to reset.

The cocotb test suite in `test/` covers basic MAC, running sums, overflow, clear priority and byte select (5 tests, passing at RTL and gate level).

## Verification status

Hardening passes DRC, LVS and antenna checks. Known limitation: max-slew violations at the single worst-case corner (slow process, 100 C, 1.60 V) only. Details are in [docs/info.md](docs/info.md).

## Documentation

See [docs/info.md](docs/info.md).

