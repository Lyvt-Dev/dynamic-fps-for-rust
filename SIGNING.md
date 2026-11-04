# Release signature

`dist/dynamic-fps-for-rust-0.1.0.hnmod.minisig` signs the exact `.hnmod` archive.
Register the public key from `dynamic-fps-for-rust.pub` with Horizon. This is the
same author key used for Fast Items for Horizon. The signature and public key
are safe to share. The private key and password are not included.

Verify with Minisign:

```text
minisign -V -p dynamic-fps-for-rust.pub -m dist/dynamic-fps-for-rust-0.1.0.hnmod -x dist/dynamic-fps-for-rust-0.1.0.hnmod.minisig
```
