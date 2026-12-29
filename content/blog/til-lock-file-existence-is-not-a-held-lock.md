---
title: "TIL: A lock file's existence does not mean the lock is held"
date: 2026-12-27
description: "A lock file left behind by a crashed process still exists, but the lock is gone. Try a non-blocking OS lock instead of checking whether the file exists."
tags: ["til", "linux", "concurrency"]
draft: false
---

If a process locks `job.lock` with `flock` and then crashes, the file stays on disk. The lock does not. The kernel releases a `flock` lock when the process closes the file or exits, so a leftover lock file says nothing about whether anyone still holds the lock.

To find out, try to take the lock without waiting:

```python
import fcntl

lock = open("job.lock", "a+")  # creates the file if it is missing
try:
    fcntl.flock(lock, fcntl.LOCK_EX | fcntl.LOCK_NB)
except BlockingIOError:
    print("another process holds the lock")
else:
    print("lock acquired")
# Keep "lock" open for as long as you hold the lock.
```

A small test script on Linux showed this. While a holder process was alive, the file existed and the non-blocking lock failed. After the holder was killed with `SIGKILL`, the file still existed, and the same lock attempt succeeded.

Deleting the lock file when you release it causes a different problem. A `flock` lock belongs to the open file, not to the path. In the same test, process C opened `job.lock` before process B deleted it. C then locked that old file, while process D opened the same path, got a new file, and locked that one. Both held an exclusive lock, on different inodes. So leave the lock file in place and let the lock itself decide who owns it.

Note that `flock` locks are advisory on local Linux file systems. A process that never calls `flock` can still write to the file. On NFS, `flock` locks are emulated with `fcntl` byte-range locks, which behave differently in some cases.

On Windows, the usual equivalent is to open the lock file and keep it open with `FileShare.None`:

```csharp
using var lockFile = new FileStream(
    "job.lock", FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.None);
```

According to the .NET docs, `FileShare.None` makes any other attempt to open the file fail until it is closed, and Windows releases file locks when the process exits or closes the handle. The Windows behavior comes from the docs and was not run here.

Source: [flock(2)](https://man7.org/linux/man-pages/man2/flock.2.html).
