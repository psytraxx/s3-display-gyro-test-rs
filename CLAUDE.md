# s3-display-gyro-test-rs

`no_std` ESP32-S3 (LilyGo T-Display S3, ST7789 170×320 8-bit parallel) test app: a BMI160 on I2C (GPIO17 SDA / GPIO18 SCL) is polled at 10 Hz and sent over an Embassy channel to a display task that draws a bubble level and gyro bars. `. ~/export-esp.sh && cargo build --release` (toolchain `esp-1.100`, pinned in `rust-toolchain.toml` and CI together; flash-test any toolchain or esp-crate bump, since a boot hang still compiles).

- Keep `lto = 'thin'` and keep `StaticCell`s at module level. The sibling `s3-display-environment-test-rs` hit an LLVM crash (`PCREL_WRAPPER`) on Xtensa with fat LTO or a `StaticCell` inside an async fn, and the same setup applies here.
- The display redraws only changed elements (partial updates). Keep it that way.
- GPIO15 (power enable) must be high to run on USB power.
- The bubble's Y axis is inverted on purpose (tilting forward moves the bubble up).
