# M.2 NGFF SSD Explained: Keys, Sizes, SATA vs NVMe

**TL;DR:** NGFF and M.2 are the same thing. M.2 describes the *shape and connector*;
SATA or NVMe describes the *speed lane* inside it.

## Cheat sheet

| Term | What it describes |
|------|-------------------|
| NGFF | Old name for M.2 (same thing) |
| M.2  | Physical shape and connector |
| SATA | Interface, about 550 MB/s |
| NVMe | Protocol over PCIe, about 3,500 MB/s and up |

## Keys

| Key | Typical interfaces | Fits |
|-----|--------------------|------|
| B   | SATA, PCIe x2      | B-key sockets |
| M   | SATA, PCIe x4 (NVMe) | M-key sockets |
| B+M | Usually SATA, some PCIe x2 | B-key or M-key sockets |

## Sizes

`2280` = 22 mm wide × 80 mm long (most common). Others: 2230, 2242, 2260, 22110.

## Before you buy

1. Check your slot's key, supported interfaces and lengths in the manual
2. Pick SATA or NVMe to match
3. Confirm the length has a mounting point
4. Match PCIe generation to what the slot can deliver
5. Plan for cooling and clearance

> Speeds are interface ceilings, not benchmark results.

📖 Full guide: https://ssdguides.com/m-2-ngff-ssd-explained/
