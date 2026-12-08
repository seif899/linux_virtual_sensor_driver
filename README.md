# Linux Virtual Sensor Driver

A Linux character device driver that exposes a **simulated sensor** (temperature, pressure, 3-axis accelerometer) at `/dev/virtual_sensor`. No hardware is needed: a kernel timer plays the role of the sensor's interrupt and produces samples, which user-space programs read through standard file operations.

The project is a hands-on study of core kernel driver concepts: character device registration, producer/consumer data paths, locking in atomic vs. process context, blocking I/O with wait queues, and a shared kernel/user ABI.

**Status:** in progress. Implemented steps are marked below.

## Architecture

```
 USER SPACE   ┌──────────────────────────────────────────┐
              │  app: open / read / poll / ioctl / fasync│
              └───────────────┬──────────────────────────┘
                              │  /dev/virtual_sensor
 ═════════════════════════════╪═══════════════════════════
 KERNEL SPACE   ┌─────────────▼─────────────┐
                │  file_operations (fops)   │
                └───────┬───────────┬───────┘
                        │           │
              ┌─────────▼───┐   ┌───▼───────────┐
              │ ring buffer │   │  wait queue   │
              │ (spinlock)  │   │  (sleepers)   │
              └─────────▲───┘   └───▲───────────┘
                        │ push      │ wake_up
                    ┌───┴───────────┴───┐
                    │  timer (softirq)  │  ← fake "interrupt"
                    │  generate sample  │
                    └───────────────────┘
```

The timer callback runs in atomic (softirq) context and pushes samples into a ring buffer, then wakes any sleeping readers. `read()` runs in process context, pops samples, and copies them to user space.

## Project layout

```
.
├── include/
│   └── vs_uapi.h        # sample struct shared by kernel and user space
├── driver/
│   ├── Makefile
│   ├── vs_device.h      # central device struct
│   ├── vs_main.c        # module init/exit, wires components together
│   ├── vs_chrdev.[ch]   # char device + /dev node registration
│   ├── vs_fops.[ch]     # file operations (open, release, read)
│   ├── vs_sampler.[ch]  # timer-driven sample generator
│   └── vs_ringbuf.[ch]  # spinlock-protected ring buffer
└── app/
    └── reader.c         # user-space reader
```

## Sample format

Defined in `include/vs_uapi.h` and shared by the driver and applications. Integer units only, since the kernel avoids floating point.

```c
struct vs_sample {
    __u64 timestamp_ns;
    __s32 temperature_mC;   /* milli-degrees Celsius: 25000 = 25.000 C */
    __s32 pressure_Pa;
    __s32 accel_mg[3];      /* x, y, z in milli-g: 1000 = 1 g */
    __u32 reserved;         /* explicit padding, always 0 */
};                          /* 32 bytes */
```

`read()` always transfers whole samples, so the buffer passed to it must be at least `sizeof(struct vs_sample)` bytes.

## Design notes

- **Locking.** The ring buffer is shared between the timer (softirq context, cannot sleep) and `read()` (process context). It is protected by a spinlock, taken with `spin_lock_bh` to prevent a same-CPU softirq deadlock. `copy_to_user()` is always done outside the lock.
- **Ring buffer.** Fixed capacity (power of two) with free-running head/tail counters. When full, the **oldest** sample is dropped and counted.
- **Blocking reads.** `read()` sleeps on a wait queue via `wait_event_interruptible()` until data arrives, and is interruptible by signals. With `O_NONBLOCK` it returns `-EAGAIN` instead. If at least one sample was copied, it returns immediately rather than waiting for more.
- **Teardown order.** On unload the timer is stopped (`del_timer_sync`) before the chardev is removed and the buffer freed, so nothing touches freed memory.
- **Multiple readers** share one stream: each sample is delivered to exactly one reader.

## Requirements

- Linux with matching kernel headers (developed and tested on Ubuntu with kernel 6.8)
- `build-essential`, `linux-headers-$(uname -r)`, `kmod`

```bash
sudo apt update
sudo apt install build-essential linux-headers-$(uname -r) kmod
```

The code uses the kernel 6.4+ `class_create(name)` signature. Older kernels need the two-argument form.

> Load kernel modules in a **virtual machine** and take a snapshot first. A bug in kernel code can crash the whole system.

## Build and run

```bash
# build the module
cd driver
make

# load it
sudo insmod virtual_sensor.ko
ls -l /dev/virtual_sensor
sudo dmesg | tail

# build and run the reader
cd ../app
gcc -Wall -I../include reader.c -o reader
sudo ./reader          # blocking reads
sudo ./reader -n       # non-blocking reads (prints EAGAIN when empty)

# unload
sudo rmmod virtual_sensor
sudo dmesg | tail      # shows total dropped samples
```

If `insmod` fails with `Key was rejected by service`, Secure Boot is enabled; disable it in the VM firmware settings or sign the module.

## Roadmap

- [x] Step 1: module skeleton
- [x] Step 2: character device and `/dev/virtual_sensor` node
- [x] Step 3: timer-driven sample generator
- [x] Step 4: ring buffer with spinlock
- [x] Step 5: wait queues, blocking and non-blocking `read()`
- [ ] Step 6: `poll()` / `select()` / `epoll` support
- [ ] Step 7: `ioctl` interface (sampling rate, flush, mode) with a mutex for configuration
- [ ] Step 8: asynchronous notification (`fasync` / `SIGIO`)
- [ ] Step 9: device statistics (produced, dropped, read)
- [ ] Step 10: concurrency stress tests (multiple readers, rate changes, unload while open), checked with `lockdep` / `KASAN`

## License

GPL-2.0, as required for Linux kernel modules (`MODULE_LICENSE("GPL")`).