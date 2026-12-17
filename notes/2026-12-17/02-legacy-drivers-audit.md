# legacy-drivers #40 audit
- Only dplix and pocketjet use the cupsRaster API. Both read one line per call so they are safe.
- lbp660 and m2300w use foomatic-rip with PostScript input.
- Posted the report on issue #40. No code change needed.
