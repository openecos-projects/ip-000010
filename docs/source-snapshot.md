# Source Snapshot

This repository packages the `psram` IP as `ip-000010` for catalog review.

The source baseline is the `20250627` tapeout project code. The RTL in this
repository should be treated as a project source snapshot rather than an
automatically synchronized mirror of upstream `main`.

Observed upstream context from the local `new_ip/psram` checkout:

- Repository: `https://github.com/oscc-ip/psram`
- Branch: `main`
- Commit: `8688e39c548f9414a1d09482ed62c05adc0b4e65`
- Commit date: `2024-10-20 14:44:10 +0800`
- Commit subject: `fix: hold rvalid high when rvalid trigger`

The packaged RTL also includes local common support modules required to
compile and simulate the IP standalone for catalog review.
