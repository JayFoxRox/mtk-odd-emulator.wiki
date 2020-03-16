* [Partial pseudocode and analysis of SDG605B x010 firmware](https://gist.github.com/JayFoxRox/6b2adee2ea3c5ebd164d8f6e4c4c5a8a).
* [Some notes about SDG605B firmware on xboxhacker.net](https://web.archive.org/web/20070301025042/http://www.xboxhacker.net/index.php?topic=76.680#msg2122).
* Contact JayFoxRox via http://jannikvogel.de/ (Can possibly provide some information or resources which aren't easy to share: Ghidra database or similar).

## RAM dumping script

To generate a RAM dumping script you can use:

```py
#!/usr/bin/env python3
size = 0x1000
addr = 0
while addr < 0x80000:
  hi = (addr >> 16) & 0xFF
  mi = (addr >> 8) & 0xFF
  lo = (addr >> 0) & 0xFF
  size_hi = (size >> 8) & 0xFF
  size_lo = (size >> 0) & 0xFF
  print("./sg_raw -r %d --outfile=%05X.bin CDROM1 F2 05 00 %02X %02X %02X 00 00 %02X %02X" % (size, addr, hi,mi,lo, size_hi, size_lo))
  addr += size
```