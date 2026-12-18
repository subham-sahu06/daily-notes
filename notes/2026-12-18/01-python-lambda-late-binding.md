# Python lambda late binding
- A lambda made inside a loop uses the LAST value of the loop variable when it runs.
- Seen in system-config-printer: error_handler=lambda e: self._error(uri, e).
- Fix: functools.partial(self._error, uri) captures the value at creation time.
