Welcome to the spdk wiki!

./build/examples/hello_bdev -c ./examples/bdev/hello_world/bdev.json -b Malloc0
```
./build/examples/hello_bdev -c ./examples/bdev/hello_world/bdev.json -b Malloc0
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

./build/examples/hello_blob ./examples/blob/hello_world/hello_blob.json
```
root@localhost /h/b/spdk (baituo_spdk_learning_0113)# ./build/examples/hello_blob ./examples/blob/hello_world/hello_blob.json 
baituo baituo_print_log_level, loglevel=0, printlevel=0
baituo baituo_set_log_level, loglevel=4, printlevel=4
[2025-01-13 21:28:35.181220] nvc/ftl_nvc_dev.c:  46:ftl_nv_cache_device_register: *NOTICE*: Registered NV cache device, name: bdev
[2025-01-13 21:28:35.181972] nvc/ftl_nvc_dev.c:  46:ftl_nv_cache_device_register: *NOTICE*: Registered NV cache device, name: bdev-non-vss
[2025-01-13 21:28:35.182129] base/ftl_base_dev.c:  48:ftl_base_device_register: *NOTICE*: [FTL] Registered base device, name: base_bdev
[2025-01-13 21:28:35.185335] hello_blob.c: 423:main: *NOTICE*: entry
[2025-01-13 21:28:35.189307] Starting SPDK v25.01-pre git sha1 e01cb43b8 / DPDK 24.03.0 initialization...
[2025-01-13 21:28:35.189465] [ DPDK EAL parameters: hello_blob --no-shconf -c 0x1 --huge-unlink --no-telemetry --log-level=lib.eal:6 --log-level=lib.cryptodev:5 --log-level=lib.power:5 --log-level=user1:6 --base-virtaddr=0x200000000000 --match-allocations --file-prefix=spdk_pid136137 ]
[2025-01-13 21:28:35.220409] app.c: 919:spdk_app_start: *NOTICE*: Total cores available: 1
[2025-01-13 21:28:35.278919] reactor.c: 995:reactor_run: *NOTICE*: Reactor started on core 0
[2025-01-13 21:28:35.432257] hello_blob.c: 386:hello_start: *NOTICE*: entry
[2025-01-13 21:28:35.434295] hello_blob.c: 345:bs_init_complete: *NOTICE*: entry
[2025-01-13 21:28:35.434329] hello_blob.c: 353:bs_init_complete: *NOTICE*: blobstore: 0x3b495230
[2025-01-13 21:28:35.434342] hello_blob.c: 332:create_blob: *NOTICE*: entry
[2025-01-13 21:28:35.434359] hello_blob.c: 311:blob_create_complete: *NOTICE*: entry
[2025-01-13 21:28:35.434367] hello_blob.c: 319:blob_create_complete: *NOTICE*: new blob id 4294967296
[2025-01-13 21:28:35.434402] hello_blob.c: 280:open_complete: *NOTICE*: entry
[2025-01-13 21:28:35.434421] hello_blob.c: 290:open_complete: *NOTICE*: blobstore has FREE clusters of 15
[2025-01-13 21:28:35.434445] hello_blob.c: 256:resize_complete: *NOTICE*: resized blob now has USED clusters of 15
[2025-01-13 21:28:35.434480] hello_blob.c: 233:sync_complete: *NOTICE*: entry
[2025-01-13 21:28:35.434543] hello_blob.c: 195:blob_write: *NOTICE*: entry
[2025-01-13 21:28:35.434574] hello_blob.c: 178:write_complete: *NOTICE*: entry
[2025-01-13 21:28:35.434599] hello_blob.c: 153:read_blob: *NOTICE*: entry
[2025-01-13 21:28:35.434624] hello_blob.c: 126:read_complete: *NOTICE*: entry
[2025-01-13 21:28:35.434649] hello_blob.c: 140:read_complete: *NOTICE*: read SUCCESS and data matches!
[2025-01-13 21:28:35.434670] hello_blob.c: 106:delete_blob: *NOTICE*: entry
[2025-01-13 21:28:35.434924] hello_blob.c:  87:delete_complete: *NOTICE*: entry
[2025-01-13 21:28:35.434977] hello_blob.c:  50:unload_complete: *NOTICE*: entry
[2025-01-13 21:28:35.461458] hello_blob.c: 459:main: *NOTICE*: SUCCESS!
```


