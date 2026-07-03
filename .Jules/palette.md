## $(date +%Y-%m-%d) - [Clean CLI Log Previews]
**Learning:** In text-based interfaces or CLI logs where newlines are replaced by symbols (like `↵`) for single-line display, trailing/leading newlines will become visible garbage characters if not stripped *before* replacement. Python's `.strip()` won't recognize `↵` as whitespace.
**Action:** Always apply `.strip()` *before* converting structural characters into visible symbols in text preview formatting.
