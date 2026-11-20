# Copy-on-Write verification

Run `make qemu-nox` from `xv6-proj3`, then run the following commands in the xv6 shell.

| Command | Observed result | What it checks |
| --- | --- | --- |
| `test_cow1` | `TEST1: OK` | Fork consumes the expected number of free pages. |
| `test_cow2` | `TEST2: OK` | Free pages return to the original count after the child exits and the parent waits. |
| `test_cow3` | `TEST3: OK` | A child write to a shared page consumes one additional free page. |
