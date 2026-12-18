# Running system-config-printer tests locally
- Generate config.py and cupshelpers/config.py from the .in files with sed.
- Use xvfb-run so no GTK window opens on the real screen.
- test_newprinter.py hangs when it can reach a real CUPS server, so wrap tests in timeout.
