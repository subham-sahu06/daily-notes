# Review of system-config-printer PR #516
- Bug: lookup table keyed by (name, stype, domain), so dnssd:// and ipp:// URIs overwrote each other.
- Fix binds the URI into each Avahi callback.
- test_dnssdresolve.py: 17 passed locally.
