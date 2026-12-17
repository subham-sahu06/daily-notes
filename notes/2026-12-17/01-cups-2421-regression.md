# CUPS 2.4.21 raster regression
- cupsRasterReadPixels() now returns 0 unless the length is exactly cupsBytesPerLine.
- Drivers that read many lines per call (Epson escpr 128 lines, Canon UFR II) print blank pages.
- Safe pattern: one call per line with header.cupsBytesPerLine.
