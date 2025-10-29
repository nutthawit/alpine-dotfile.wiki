## The problem

The problem is that when you compile Rust code on Alpine Linux (specifically targeting `target.x86_64-unknown-linux-musl`), rustc will use a static linker by default.

That causes the following error:

```sh
lat3430:~/smithay/smithay/anvil$ cargo build --no-default-features --features winit,x11,xwayland
   Compiling smithay v0.7.0 (/home/tie/smithay/smithay)
   Compiling winit v0.30.12
   Compiling anvil v0.0.1 (/home/tie/smithay/smithay/anvil)
error: linking with `cc` failed: exit status: 1
  |
  = note:  "cc" "-m64" "<sysroot>/lib/rustlib/x86_64-unknown-linux-musl/lib/self-contained/rcrt1.o" "<sysroot>/lib/rustlib/x86_64-unknown-linux-musl/lib/self-contained/crti.o" "<sysroot>/lib/rustlib/x86_64-unknown-linux-musl/lib/self-contained/crtbeginS.o" "/tmp/rustcnrlOEo/symbols.o" "<52 object files omitted>" "-Wl,--as-needed" "-Wl,-Bstatic" "/home/tie/smithay/smithay/target/debug/deps/{libanvil-8e15854133be0c35,libxkbcommon-8930ece6b4f729ab}.rlib" "-lxkbcommon" "/home/tie/smithay/smithay/target/debug/deps/{librand-ce28c1c733d94dd8,librand_chacha-4279ca25a468cec3,librand_core-d9311ad73a5a45d5,libgetrandom-86b3299f134d8b9e,libsmithay-86a080d383b5eab8}.rlib" "-lgbm" "/home/tie/smithay/smithay/target/debug/deps/{liberrno-4a20a9b99c047d2a,libappendlist-bce8b3ee41c041af,libtempfile-62dc6c046d8d9edb,libfastrand-7276deee9fd582db,libencoding_rs-f9fec1a52fe696f1,libwayland_protocols_misc-1bd34f1b87fb6cc8,librand-9a656666cdd773b5,librand_chacha-548d13c2b9a31044,libppv_lite86-1ff67f0f2956383b,librand_core-c97a145f84f0dca1,libatomic_float-6a25c40f79615396,libsha2-e9f56a086bf84841,libcpufeatures-6341de4743a3f5df,libdigest-fcffa3f1a6c96fae,libblock_buffer-bca51743adbe9ecb,libcrypto_common-ea3629b81199d5f3,libgeneric_array-5d4a8bb91e19aba5,libtypenum-ebb68666c882df9c,libscopeguard-97055dce97136c2a,libwinit-344b7cca4cff02d8,libpercent_encoding-0e18f224f430a0cf,libx11rb-511e23930df363cc,libgethostname-f7bcb398834b900a,libas_raw_xcb_connection-4cfc8d9cc4992198,libx11rb_protocol-e7434b08aca38416,libwayland_protocols_plasma-ea5f8c77b6bb0bb5,libahash-08c237c7978feefb,libgetrandom-ccc6c040c4c03078,libzerocopy-da1ca4f714e99f6e,libsmithay_client_toolkit-95f9140f182bb50f,libwayland_cursor-ed0600298c7205e1,libwayland_protocols_wlr-dab6ec4760d9c440,libwayland_protocols-5ea27b915cd6259c,libwayland_csd_frame-796c050b22758b07,libcalloop_wayland_source-e9d34802f5cea50b,libwayland_client-c405a4e59670555a,libcalloop-6d620a662c9ac3ef,libthiserror-a6fa0de77db86427,libx11_dl-0a3145373861713a}.rlib" "-ldl" "/home/tie/smithay/smithay/target/debug/deps/{libxkbcommon_dl-626c32a35a5d6ed4,libsmol_str-8685f429b0ac24d1,libcursor_icon-5e7413b7e73844d4,libdpi-52ca38d9dde16838,libraw_window_handle-bb2d696f18a66403,libwayland_egl-0b82fdd668cdf849,libthiserror-baddd1f7ad403925,libcgmath-1091f6e61db809b8,libapprox-b3cce3f5737fd8ae,libnum_traits-f83366a94138c0fb,libwayland_server-d3c9df990dfa3623,libwayland_backend-dfd8aad296f4be73,libdowncast_rs-73dd27c8d24dbf76,libscoped_tls-3df57b8d7c2ed13d,libwayland_sys-5773b467aa802365,libdlib-0d096a70cb4b3e9a,libxkbcommon-2b3c1249189f7465}.rlib" "-lxkbcommon" "/home/tie/smithay/smithay/target/debug/deps/{libxkeysym-cfd0fb9136987f60,libmemmap2-636573033cd600fb,libash-78f07fa1277859e8,liblibloading-0630753eb7b4ff71}.rlib" "-ldl" "/home/tie/smithay/smithay/target/debug/deps/{libgbm-94c9122b35e52814,libgbm_sys-0537d82461f6410a}.rlib" "-lgbm" "/home/tie/smithay/smithay/target/debug/deps/{liblibc-501c10e6fb8330b6,libindexmap-2781ba04c17fca44,libequivalent-f015a1f7b0784ab2,libhashbrown-c709398560025e8e,libdrm-4a78b00cc7658fb7,libbytemuck-7992d7e6c3a0c73c,libdrm_ffi-33a8d3d2d046a9b6,librustix-e80a36391b4299de,liblinux_raw_sys-b8151950e220fb14,libdrm_sys-9369a5c5439598e0,liblinux_raw_sys-850fa3c77f6a4865,libdrm_fourcc-57ac7f9e127d07d4,libcalloop-de0329808cc0f63b,libpolling-6d9c3331b6ee3006,librustix-c0237a25af8804d0,libbitflags-52b8305c7e2b410b,liblinux_raw_sys-3d223c4efc0ec112,libxcursor-b6236955db3d6be6,libtracing_subscriber-9963b3cc52cbcf82,libsmallvec-fdb8f89dc6198304,libsharded_slab-f48c2ef495a91de7,liblazy_static-98671ae72861abce,libmatchers-6b9c799d34a21bea,libregex_automata-47c8867efd60128a,libregex_syntax-4c074774a76e8b34,libnu_ansi_term-f8ea0da30dbca8d1,libthread_local-48dd8468decdd2b4,libcfg_if-7be72e3ff395983d,libtracing_log-6e4378170356c27c,libtracing-d78cee540a758350,liblog-d4f8916e905c328a,libpin_project_lite-c9b3bef15c6a172c,libtracing_core-472ad489617b4392,libonce_cell-ad5e2d4a4af13c9b,libprofiling-76f853cfa8783010}.rlib" "<sysroot>/lib/rustlib/x86_64-unknown-linux-musl/lib/{libstd-*,libpanic_unwind-*,libobject-*,libmemchr-*,libaddr2line-*,libgimli-*,librustc_demangle-*,libstd_detect-*,libhashbrown-*,librustc_std_workspace_alloc-*,libminiz_oxide-*,libadler2-*,libunwind-*}.rlib" "-lunwind" "<sysroot>/lib/rustlib/x86_64-unknown-linux-musl/lib/{libcfg_if-*,liblibc-*}.rlib" "-lc" "<sysroot>/lib/rustlib/x86_64-unknown-linux-musl/lib/{librustc_std_workspace_core-*,liballoc-*,libcore-*,libcompiler_builtins-*}.rlib" "-L" "/tmp/rustcnrlOEo/raw-dylibs" "-Wl,-Bdynamic" "-Wl,--eh-frame-hdr" "-Wl,-z,noexecstack" "-nostartfiles" "-L" "/usr/lib" "-L" "/usr/lib" "-L" "<sysroot>/lib/rustlib/x86_64-unknown-linux-musl/lib/self-contained" "-L" "<sysroot>/lib/rustlib/x86_64-unknown-linux-musl/lib" "-o" "/home/tie/smithay/smithay/target/debug/deps/anvil-b3b058aa6170b40d" "-Wl,--gc-sections" "-static-pie" "-Wl,-z,relro,-z,now" "-nodefaultlibs" "<sysroot>/lib/rustlib/x86_64-unknown-linux-musl/lib/self-contained/crtendS.o" "<sysroot>/lib/rustlib/x86_64-unknown-linux-musl/lib/self-contained/crtn.o"
  = note: some arguments are omitted. use `--verbose` to show all linker arguments
  = note: ld: error: unable to find library -lgbm
          ld: error: unable to find library -lgbm
          cc: error: linker command failed with exit code 1 (use -v to see invocation)


error: could not compile `anvil` (bin "anvil") due to 1 previous error
```

That error tells you that the linker cannot create a static link to the GBM library.

Even if you have installed mesa-dev and mesa-gbm, it still cannot find the GBM static library.
That is because Mesa normally builds GBM (Generic Buffer Manager) as a shared library. Consequently, the static library (usually libgbm.a) is not produced by default because:
- GBM is designed as part of a shared graphics stack.
- Linking statically can break ABI expectations (DRI drivers, EGL, etc. expect shared linkage).

You can check `gbm` library by:

```sh
lat3430:~/smithay/smithay/anvil$ ss find /usr -name "*gbm*"
/usr/lib/gbm
/usr/lib/gbm/dri_gbm.so
/usr/lib/libgbm.so.1
/usr/lib/libgbm.so.1.0.0
/usr/lib/pkgconfig/gbm.pc
/usr/lib/libgbm.so
/usr/include/gbm.h
/usr/include/gbm_backend_abi.h
```

To solve this problem, you need to set the `rustflags` to force the `rustc` compiler to link in dynamic mode.

1. Create `~/.cargo/config.toml` with following content:

```toml
[target.x86_64-unknown-linux-musl]
rustflags = [
    # Force use dynamic linker
    "-C", "target-feature=-crt-static",
    # Optional: use `clang-22` linker instead of `cc` (GNU gcc)
    "-C", "linker=clang-22",
]
```

2. Re compile again

3. Run `anvil`

```sh
export LD_LIBRARY_PATH=/home/tie/.rustup/toolchains/stable-x86_64-unknown-linux-musl/lib/rustlib/x86_64-unknown-linux-musl/lib/
./target/debug/anvil --winit
```

>[!TIP]
>Run `rustc -C help` to view detail of each options

## See also

- [https://doc.rust-lang.org/reference/linkage.html#static-and-dynamic-c-runtimes](https://doc.rust-lang.org/reference/linkage.html#static-and-dynamic-c-runtimes)
- [https://lld.llvm.org/](https://lld.llvm.org/)
- [https://doc.rust-lang.org/cargo/reference/config.html](https://doc.rust-lang.org/cargo/reference/config.html)
- [https://doc.rust-lang.org/cargo/appendix/glossary.html#target](https://doc.rust-lang.org/cargo/appendix/glossary.html#target)
- [https://doc.rust-lang.org/cargo/reference/config.html#buildrustflags](https://doc.rust-lang.org/cargo/reference/config.html#buildrustflags)
- [https://doc.rust-lang.org/cargo/commands/cargo-rustc.html](https://doc.rust-lang.org/cargo/commands/cargo-rustc.html)

