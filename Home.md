Welcome to the spdk wiki!

./build/examples/hello_bdev -c ./examples/bdev/hello_world/bdev.json -b Malloc0
```
[2025-01-13 21:09:24.815282] nvc/ftl_nvc_dev.c:  46:ftl_nv_cache_device_register: *NOTICE*: Registered NV cache device, name: bdev
[2025-01-13 21:09:24.815691] nvc/ftl_nvc_dev.c:  46:ftl_nv_cache_device_register: *NOTICE*: Registered NV cache device, name: bdev-non-vss
[2025-01-13 21:09:24.817332] base/ftl_base_dev.c:  48:ftl_base_device_register: *NOTICE*: [FTL] Registered base device, name: base_bdev
[2025-01-13 21:09:24.823387] Starting SPDK v25.01-pre git sha1 e01cb43b8 / DPDK 24.03.0 initialization...
[2025-01-13 21:09:24.823463] [ DPDK EAL parameters: hello_bdev --no-shconf -c 0x1 --huge-unlink --no-telemetry --log-level=lib.eal:6 --log-level=lib.cryptodev:5 --log-level=lib.power:5 --log-level=user1:6 --base-virtaddr=0x200000000000 --match-allocations --file-prefix=spdk_pid133102 ]
[2025-01-13 21:09:24.844949] app.c: 919:spdk_app_start: *NOTICE*: Total cores available: 1
[2025-01-13 21:09:24.909177] reactor.c: 995:reactor_run: *NOTICE*: Reactor started on core 0
[2025-01-13 21:09:25.049003] hello_bdev.c: 222:hello_start: *NOTICE*: Successfully started the application
[2025-01-13 21:09:25.049062] hello_bdev.c: 231:hello_start: *NOTICE*: Opening the bdev Malloc0
[2025-01-13 21:09:25.049075] hello_bdev.c: 244:hello_start: *NOTICE*: Opening io channel
[2025-01-13 21:09:25.049962] hello_bdev.c: 138:hello_write: *NOTICE*: Writing to the bdev
[2025-01-13 21:09:25.049995] hello_bdev.c: 117:write_complete: *NOTICE*: bdev io write completed successfully
[2025-01-13 21:09:25.050005] hello_bdev.c:  84:hello_read: *NOTICE*: Reading io
[2025-01-13 21:09:25.050014] hello_bdev.c:  65:read_complete: *NOTICE*: Read string from bdev : Hello World!
[2025-01-13 21:09:25.050024] hello_bdev.c:  74:read_complete: *NOTICE*: Stopping app
```



