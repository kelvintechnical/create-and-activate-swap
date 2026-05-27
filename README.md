# Lab: Create and Activate Swap Space

**Series:** linux-ops-mastery — RHCSA Storage & Memory Management
**Subjects covered:** `mkswap`, `swapon`, `swapoff`, `/proc/swaps`, `free -h`, `swapon --show`, `swaplabel`, `/etc/fstab` swap entry by UUID, file-backed swap with `fallocate`/`dd`, `chmod 600`, `blkid`, swap priority, dynamic memory pressure
**Career arcs covered:** RHCSA (Configure and manage swap, persistent storage configuration objectives), RHCE (Ansible playbooks that provision swap on fresh VMs), SRE (capacity planning and OOM forensics), DevOps (CI/CD runner memory headroom), AI/MLOps (training-job swap to prevent OOM-kill on tight GPU boxes)
**Prerequisite:** Comfort with file ownership/permissions (`chmod`, `chown`), reading `/etc/fstab` fields, basic `dd`/`fallocate`
**Time Estimate:** 40 to 60 minutes
**Difficulty arc:** Tasks 1–3 inspect and prepare · 4–6 format and activate · 7–9 verify, label, and persist · 10 capstone activate → persist → drain → delete

---

## Objective

Build a complete mental model of **swap space** on a modern Linux box — what it is, when the kernel reaches for it, how to add it on demand, and how to remove it cleanly when the workload no longer needs the headroom. By the end of this lab you can create a swap-backed file, format it with `mkswap`, activate it with `swapon`, verify it three different ways (`free -h`, `swapon --show`, `cat /proc/swaps`), persist it through `/etc/fstab` by UUID, and tear the whole thing down in a single capstone sequence.

The capstone is the **enable → verify → persist → drain → delete** sequence: create `/var/tmp/swap-lab120.img`, turn it on, prove it's active, write the fstab line, then reverse every step in order so the VM is bit-for-bit identical to its pre-lab state. This is the exact muscle memory the RHCSA exam tests when a ticket says "the server needs another 512 MB of swap by tomorrow."

> This lab uses a **file-backed swap** (`/var/tmp/swap-lab120.img`) rather than a partition on `/dev/vdb`. Files are safer for a lab environment — no risk of overwriting an existing partition table — and the commands are identical for partition-backed swap once you swap (pun intended) `/var/tmp/swap-lab120.img` for `/dev/vdb2`. **Run this lab on a disposable lab VM only.**

---

## Concept: Swap Is RAM's Pressure-Release Valve

When physical RAM fills up, the Linux kernel has two choices: kill a process (the OOM killer) or move the **least-recently-used memory pages** to disk. The disk-backed region that holds those evicted pages is called **swap**. It is dramatically slower than RAM (milliseconds vs. nanoseconds), but it is the difference between a sluggish server and a dead one.

```
            ┌────────────────────────────┐
            │       Physical RAM         │
            │  (fast, finite, expensive) │
            └──────────────┬─────────────┘
                           │ pressure: RAM > 95% used
                           ▼
            ┌────────────────────────────┐
            │   Page out: kswapd evicts  │
            │   cold pages to swap       │
            └──────────────┬─────────────┘
                           │ writes 4 KB pages
                           ▼
            ┌────────────────────────────┐
            │  Swap area on disk         │
            │  /var/tmp/swap-lab120.img  │  ◀── this lab
            │  /dev/vdb2 (partition)     │
            │  /dev/sda3 (legacy)        │
            └──────────────┬─────────────┘
                           │ page back in on access
                           ▼
            ┌────────────────────────────┐
            │  Process resumes (slowly)  │
            └────────────────────────────┘
```

Swap can live in two places: a **partition** (the classic answer, what installers create) or a **file** (the elastic answer, what you reach for on a running system that can't be re-partitioned). The kernel does not care which — `swapon` reads the signature that `mkswap` wrote and treats the bytes the same way. The difference is **lifecycle**: files are easy to create, resize (recreate), and delete; partitions require `parted` and a reboot to resize.

The implication for the exam: the RHCSA objective is "configure and verify swap space." That means **`mkswap` → `swapon` → `/etc/fstab` → reboot → still active**. Get those four steps in muscle memory and the swap question on EX200 is a 90-second checkbox.

---

## 📜 Why Swap Exists — The Story

In the early Unix days, when 8 MB of RAM cost more than a car, swap was not optional — it was the only way to run a multi-user system. Programs were paged in and out constantly; a heavily loaded VAX spent more time moving pages than computing on them. The very name "swap" comes from the act of *swapping* an entire process's memory image out to a dedicated disk region to make room for another.

Linux inherited that model from BSD and SVR4 but refined it. Modern Linux does **demand paging** (only the pages actively used are in RAM), so swap is no longer a per-process snapshot — it is a kernel-managed pool of 4 KB slots that hold whatever cold pages the **kswapd** kernel thread decides to evict. The `vm.swappiness` sysctl knob (0–100) tunes how aggressively kswapd reaches for swap vs. dropping clean page cache.

In the cloud era, swap got controversial. Cloud images on AWS, Azure, and GCP often ship **without** swap, on the theory that you should scale up to a larger instance instead of paging to slow EBS storage. That argument holds for stateless web tiers — but it falls apart the moment a developer SSHes into the box and tries to compile something memory-hungry, or a cron job spikes a Python process to 2 GB of resident size. The result is the OOM killer reaping the wrong process and a 3 AM page.

The compromise pattern that emerged is **small, file-backed swap**: 512 MB to 2 GB on `/var` (or wherever has free space), enough to absorb spikes without inviting the system to grind. That is exactly what this lab builds.

---

## 📚 Reference Table

| Goal | Command |
|---|---|
| Show current swap usage | `free -h` |
| List active swap areas (kernel view) | `cat /proc/swaps` |
| List active swap areas (tabular) | `swapon --show` |
| Create empty file (fast, sparse-friendly) | `fallocate -l 512M /var/tmp/swap-lab120.img` |
| Create empty file (slow, zeroed) | `dd if=/dev/zero of=/var/tmp/swap-lab120.img bs=1M count=512 status=progress` |
| Restrict permissions on swap file | `chmod 600 /var/tmp/swap-lab120.img` |
| Write swap signature | `sudo mkswap /var/tmp/swap-lab120.img` |
| Write swap signature with label | `sudo mkswap -L lab120swap /var/tmp/swap-lab120.img` |
| Activate swap | `sudo swapon /var/tmp/swap-lab120.img` |
| Activate swap with priority | `sudo swapon -p 10 /var/tmp/swap-lab120.img` |
| Deactivate swap | `sudo swapoff /var/tmp/swap-lab120.img` |
| Deactivate all swap | `sudo swapoff -a` |
| Show / change swap label | `sudo swaplabel /var/tmp/swap-lab120.img` |
| Get UUID of swap area | `sudo blkid /var/tmp/swap-lab120.img` |
| Persist in fstab (by UUID) | `UUID=… none swap defaults 0 0` |
| Reload fstab swap entries | `sudo swapon -a` |
| Verify fstab without applying | `sudo findmnt --verify --verbose` (mount-side) / `sudo swapon -a -v` |

### Swap-state mental model

| State | Evidence | How to get there |
|---|---|---|
| File exists, no signature | `file FILE` says "data" | `fallocate` or `dd`; not yet `mkswap` |
| File has signature, inactive | `blkid` shows `TYPE="swap"`; not in `/proc/swaps` | After `mkswap`, before `swapon` |
| Active, not persistent | In `/proc/swaps`; not in `/etc/fstab` | After `swapon`, no fstab line yet |
| Active, persistent | In `/proc/swaps` **and** `/etc/fstab` | Both `swapon` and fstab edited |
| Inactive, persistent (dangling) | Not in `/proc/swaps`; still in `/etc/fstab` | After `swapoff` without removing fstab line |

> The fifth state is the bug. Removing a swap file while a stale fstab line still references it makes the **next reboot fail to mount**. The capstone of this lab teaches you to tear down in the **correct order**: `swapoff` first, then remove the fstab line, then delete the file. Never the other way around.

---

## 🎯 Career Pathway

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | "Configure and manage swap" is an explicit EX200 objective. Expect a ticket: "add 512 MB of swap and make it survive reboot." This lab is the answer. |
| **RHCE candidate** | Ansible's `ansible.posix.mount` module handles swap entries with `fstype=swap`; the parameters in this lab map 1:1 to the module's `src`, `path`, `opts`, `state`. |
| **SRE / Platform** | Capacity planning means knowing when to add swap vs. when to scale up. After an OOM-kill incident, you'll add a small file-backed swap as a stop-gap while the right-sizing PR is reviewed. |
| **DevOps** | CI runners that compile or run integration tests need a small swap to absorb peaks. The Terraform module that builds the runner image often calls this exact sequence in a `user-data` script. |
| **AI / MLOps** | Tight VRAM/RAM boxes running PyTorch/Transformers can OOM during dataloader spikes; 1–2 GB of swap keeps the job alive long enough to checkpoint and restart on a bigger box. |

---

## 🔧 The 10 Tasks

> Each task is structured for maximum understanding. After **Purpose** and the code block, every task includes: **Human-Readable Breakdown**, **Reading it left to right**, **The story**, **Expected output**, and three small reference tables — **Switches** and **Troubleshoot**.

---

### Task 1 — Inspect the current swap state and prepare a workspace

**Purpose:** Capture a baseline of memory and swap *before* you change anything, so the diff after activation is unambiguous.

```bash
mkdir -p ~/swap-lab/{logs,scratch}
cd ~/swap-lab
free -h | tee logs/before-free.txt
swapon --show | tee logs/before-swapon.txt
cat /proc/swaps | tee logs/before-proc-swaps.txt
df -h /var/tmp | tee logs/before-df.txt
```

**Human-Readable Breakdown:**
> "Hey shell, make me a lab workspace with `logs/` and `scratch/` subfolders. Then snapshot four things: total/used RAM (`free -h`), the kernel's tabular view of active swap (`swapon --show`), the raw `/proc/swaps` interface, and the free space on `/var/tmp` (since that's where the swap file will live). `tee` writes each output both to the terminal *and* to a log file under `logs/` — that way the before/after diff in Task 6 is forensically clean."

**Reading it left to right:**
- `mkdir -p ~/swap-lab/{logs,scratch}` → "create the lab workspace and two subfolders in one call."
- `free -h` → "**free** memory; **h**uman-readable (Mi/Gi units)."
- `tee logs/before-free.txt` → "**tee** like a plumbing T-fitting — print to stdout *and* write to file."
- `swapon --show` → "tabular view of every active swap area, with priority and type."
- `cat /proc/swaps` → "kernel's native view — single source of truth."
- `df -h /var/tmp` → "**d**isk **f**ree on the directory where the file will live; confirm 1 GB headroom."

**The story:** Never modify storage configuration without a baseline. The four snapshots in this task give you the same information from three different surfaces (`/proc/swaps` raw, `swapon --show` formatted, `free -h` summarized) so you can recognize *all three* in exam questions and troubleshooting docs. The `df -h /var/tmp` check is the safety belt — creating a 512 MB swap file on a partition with 50 MB free is a classic lab-day "device full" error. The `~/swap-lab/logs/` folder gives you artifacts to reference later in the lab and to compare against after the capstone teardown.

**Expected output:**

```
               total        used        free      shared  buff/cache   available
Mem:           1.8Gi       412Mi       1.0Gi       8.0Mi       411Mi       1.2Gi
Swap:             0B          0B          0B
NAME      TYPE       SIZE   USED PRIO
Filename                                Type            Size            Used            Priority
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda2        18G  4.2G   14G  24% /
```

**Switches**

| Token | Meaning |
|---|---|
| `mkdir -p` | Create parent chain; idempotent |
| `free -h` | Memory summary in human units |
| `tee FILE` | Write to stdout *and* FILE |
| `swapon --show` | Tabular active-swap list |
| `df -h PATH` | Disk free for the filesystem of PATH |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `swapon --show` prints only the header | No swap active (expected pre-lab) |
| `free -h` shows nonzero swap | Lab VM came with swap; that's fine — your new file will appear alongside |
| `df -h /var/tmp` shows < 600 MB free | Pick a different path (e.g., `/var`) or shrink the file to 256 MB |

---

### Task 2 — Create the empty swap file with the correct size and permissions

**Purpose:** Lay down a 512 MB file at `/var/tmp/swap-lab120.img` and lock it down to mode `600` so only root can read or write it.

```bash
sudo fallocate -l 512M /var/tmp/swap-lab120.img
sudo ls -lh /var/tmp/swap-lab120.img
sudo chmod 600 /var/tmp/swap-lab120.img
sudo ls -lh /var/tmp/swap-lab120.img
sudo file /var/tmp/swap-lab120.img
```

**Human-Readable Breakdown:**
> "Hey shell, allocate a 512 MB file at `/var/tmp/swap-lab120.img` — use `fallocate` which is instant on modern filesystems because it reserves blocks without zeroing them. Confirm the size with `ls -lh`. Then lock the file to mode `600` (owner read/write only) so no unprivileged user can peek at the swapped memory contents — page-out leaks are a real attack surface. Confirm permissions and identify the file: at this stage `file` will report it as 'data' because we haven't run `mkswap` yet."

**Reading it left to right:**
- `sudo fallocate -l 512M` → "**fall**ocate **l**ength 512 MB; reserves blocks atomically."
- `/var/tmp/swap-lab120.img` → "the swap file path. `/var/tmp` is preserved across reboots (unlike `/tmp` on some systems)."
- `chmod 600` → "owner rw, group/other no access. Mandatory for swap."
- `file FILE` → "magic-byte detection. 'data' = no recognized signature."

**The story:** `fallocate` is preferred over `dd if=/dev/zero` for two reasons: it's roughly 1000× faster (no actual write of 512 million bytes), and on filesystems with reservations it guarantees the blocks are actually available — no surprise ENOSPC when swap is finally written to. The exception is older filesystems (e.g., legacy ext3, or some FUSE mounts) where `fallocate` is not supported and you fall back to `dd if=/dev/zero of=… bs=1M count=512`. The `chmod 600` step is **not optional** — `swapon` will print a warning if the file is world-readable, because swapped pages may contain credentials, TLS keys, or PII. On the exam, leaving swap files world-readable is the kind of detail that quietly costs points on the rubric.

**Expected output:**

```
-rw-r--r--. 1 root root 512M May 27 10:15 /var/tmp/swap-lab120.img
-rw-------. 1 root root 512M May 27 10:15 /var/tmp/swap-lab120.img
/var/tmp/swap-lab120.img: data
```

**Switches**

| Token | Meaning |
|---|---|
| `fallocate -l SIZE` | Reserve blocks at length SIZE |
| `dd bs=1M count=N` | Slow zero-write alternative |
| `chmod 600` | Owner-only read/write |
| `file FILE` | Identify by magic bytes |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `fallocate: fallocate failed: Operation not supported` | Filesystem doesn't support; fall back to `dd if=/dev/zero of=… bs=1M count=512 status=progress` |
| `Permission denied` writing to `/var/tmp` | Use `sudo` for the create step |
| `ls` shows file is `0` bytes | `fallocate` succeeded but you forgot `-l`; rerun with size |

---

### Task 3 — Write the swap signature with `mkswap` and assign a label

**Purpose:** Turn the plain file into something the kernel recognizes as a swap area, and give it a human-readable label.

```bash
sudo mkswap --label lab120swap /var/tmp/swap-lab120.img
sudo file /var/tmp/swap-lab120.img
sudo blkid /var/tmp/swap-lab120.img
sudo swaplabel /var/tmp/swap-lab120.img
```

**Human-Readable Breakdown:**
> "Hey kernel, write the swap-area magic bytes (the header that says 'I am swap, my UUID is X, my label is lab120swap') into `/var/tmp/swap-lab120.img`. After `mkswap` runs, `file` will identify it as 'Linux swap', `blkid` will print the UUID and TYPE, and `swaplabel` will show the label you just embedded. Labels and UUIDs are the durable identifiers you'll use in `/etc/fstab` — names like `/var/tmp/swap-lab120.img` can move; UUIDs cannot."

**Reading it left to right:**
- `mkswap` → "**m**a**k**e **swap** — writes the swap superblock signature."
- `--label lab120swap` → "embed a human-readable label (max 15 chars on most kernels)."
- `blkid FILE` → "**bl**oc**k**-device **id**entify — prints UUID, LABEL, TYPE."
- `swaplabel FILE` → "show (or set, with `-L`) the swap area's label without re-running mkswap."

**The story:** `mkswap` does for swap what `mkfs.ext4` does for ext4 — it lays down a header. After this step, the file is no longer "data" — it is a fully-formed swap area waiting to be activated. The label is optional but recommended: in production, you might have `lab120swap`, `db-overflow-swap`, and `app-tier-swap` on the same host and labels make `/etc/fstab` entries readable at a glance. The UUID from `blkid` is the **canonical identifier** that survives renaming, moving between directories, and even — for partitions — being reassigned a different device-node number after a hot-plug. Always prefer UUIDs in fstab; device paths and filenames are second-class.

**Expected output:**

```
Setting up swapspace version 1, size = 512 MiB (536866816 bytes)
LABEL=lab120swap, UUID=2c8f3d10-1c2a-4e9f-9b6e-1a7b3c0d4e5f
/var/tmp/swap-lab120.img: Linux/i386 swap file (new style), version 1, size 131071 pages, LABEL=lab120swap, UUID=2c8f3d10-1c2a-4e9f-9b6e-1a7b3c0d4e5f
/var/tmp/swap-lab120.img: UUID="2c8f3d10-1c2a-4e9f-9b6e-1a7b3c0d4e5f" LABEL="lab120swap" TYPE="swap"
lab120swap
```

**Switches**

| Token | Meaning |
|---|---|
| `mkswap FILE` | Write swap signature |
| `--label NAME` | Embed label (≤15 chars) |
| `-U UUID` | Force a specific UUID |
| `swaplabel FILE` | Read swap label |
| `swaplabel -L NEW FILE` | Set new label without reformatting |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `mkswap: insecure permissions` warning | Re-run `chmod 600` from Task 2; rerun `mkswap` |
| `swaplabel: command not found` | `sudo dnf install -y util-linux` (should already be present) |
| `blkid` shows no UUID | `mkswap` was skipped or failed; re-run and inspect stderr |

---

### Task 4 — Activate the swap with `swapon`

**Purpose:** Hand the formatted file to the kernel so it joins the pool of swap areas available to `kswapd`.

```bash
sudo swapon /var/tmp/swap-lab120.img
sudo swapon --show
cat /proc/swaps
free -h
```

**Human-Readable Breakdown:**
> "Hey kernel, register `/var/tmp/swap-lab120.img` as an active swap area — read its header, allocate the in-memory tracking structures, and add it to the swap pool. Then verify three ways: `swapon --show` for the tabular view, `/proc/swaps` for the raw kernel interface, and `free -h` to see the new total Swap row reflect the added 512 MB. All three sources should agree."

**Reading it left to right:**
- `swapon FILE` → "**swap on** — activate FILE as a swap area."
- `swapon --show` → "show all active swap, formatted columns."
- `/proc/swaps` → "kernel's source of truth."
- `free -h` → "summary view; the Swap row's `total` column should jump by 512Mi."

**The story:** Activation is the moment the file becomes useful. Until `swapon` runs, the file is just bytes on disk — `free -h` will report `Swap: 0B`. After `swapon`, the kernel can page out cold pages to your file under memory pressure. The three verification commands matter because each surfaces different information: `/proc/swaps` shows the exact path the kernel knows; `swapon --show` adds `PRIO` (priority); `free -h` aggregates across all swap areas. On the exam, when a question says "verify swap is active," the safe answer is `swapon --show` because it covers both inspection axes (name + size + priority).

**Expected output:**

```
NAME                      TYPE SIZE USED PRIO
/var/tmp/swap-lab120.img file 512M   0B   -2
Filename                                Type            Size            Used            Priority
/var/tmp/swap-lab120.img                file            524284          0               -2
               total        used        free      shared  buff/cache   available
Mem:           1.8Gi       415Mi       1.0Gi       8.0Mi       411Mi       1.2Gi
Swap:          512Mi          0B       512Mi
```

**Switches**

| Token | Meaning |
|---|---|
| `swapon FILE` | Activate single swap area |
| `swapon -a` | Activate all swap entries in fstab |
| `swapon -p PRIO` | Set priority (higher = preferred) |
| `swapon --show` | Tabular active-swap list |
| `swapon -v` | Verbose; useful for `-a` runs |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `swapon: insecure permissions 0644, 0600 suggested` | `chmod 600` the file and rerun |
| `swapon: read swap header failed: Invalid argument` | `mkswap` was not run; do Task 3 first |
| `swapon: Device or resource busy` | Already active; check `swapon --show` |

---

### Task 5 — Assign a priority and prove multi-area precedence

**Purpose:** Show that swap supports priorities — the kernel fills higher-priority areas first.

```bash
sudo swapoff /var/tmp/swap-lab120.img
sudo swapon -p 10 /var/tmp/swap-lab120.img
swapon --show
cat /proc/swaps
```

**Human-Readable Breakdown:**
> "Hey kernel, deactivate the swap file briefly and re-activate it with priority 10. Priority is a small integer that controls fill order: higher priorities are filled first, equal priorities are striped (RAID-0 style), and the default (-2 and decreasing) means 'fill in registration order, slowest area last.' Verify the new `PRIO` value via `swapon --show`."

**Reading it left to right:**
- `swapoff FILE` → "deactivate; pages currently in this area are read back into RAM (if space)."
- `swapon -p 10 FILE` → "reactivate with priority 10."
- `swapon --show` → "verify `PRIO` column."

**The story:** Priorities matter when a host has multiple swap areas — a fast NVMe-backed swap and a slow file-backed one, for example. By giving the NVMe area a high priority (say 100) and the file area a low one (-2), you let the kernel use the fast surface first and only spill to the slow one in extreme pressure. In a single-swap-area lab, priority is cosmetic — but exam questions sometimes ask "given two swap areas with priorities 10 and 20, which fills first?" The answer is 20 (higher first), and equal priorities stripe. Memorize that ordering; it's a one-mark question that swings.

**Expected output:**

```
NAME                      TYPE SIZE USED PRIO
/var/tmp/swap-lab120.img file 512M   0B   10
Filename                                Type            Size            Used            Priority
/var/tmp/swap-lab120.img                file            524284          0               10
```

**Switches**

| Token | Meaning |
|---|---|
| `swapoff FILE` | Deactivate single area |
| `swapon -p N FILE` | Activate with priority N |
| `-1`, default | Auto-assigned, decreasing |
| `0..32767` | Manually assigned; higher = preferred |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `swapoff: cannot deactivate: Cannot allocate memory` | Not enough RAM to absorb swapped pages; free memory or reduce swap usage first |
| `PRIO` shows -2 after `-p 10` | Old `swapon` syntax; ensure flag came before the path |
| Same priority on two areas | Expected — they stripe |

---

### Task 6 — Capture the after-state and diff against Task 1

**Purpose:** Quantify the change so the lab leaves an audit trail.

```bash
free -h | tee logs/after-free.txt
swapon --show | tee logs/after-swapon.txt
cat /proc/swaps | tee logs/after-proc-swaps.txt
diff logs/before-free.txt logs/after-free.txt || true
diff logs/before-swapon.txt logs/after-swapon.txt || true
```

**Human-Readable Breakdown:**
> "Hey shell, capture the same three snapshots you took in Task 1, drop them into `logs/after-*.txt`, then `diff` the before and after pairs. The `|| true` suffix prevents the diff exit code (1 = files differ) from killing a script. A passing lab shows nonzero diff on `free.txt` (Swap row gained 512Mi) and on `swapon.txt` (new row added)."

**Reading it left to right:**
- `tee logs/after-*.txt` → "save after-state alongside the before-state from Task 1."
- `diff A B` → "line-by-line difference; exit code 1 if differ."
- `|| true` → "swallow the nonzero exit so scripts continue."

**The story:** Forensics is the discipline of *proving* a change took effect. Three diffs across three different surfaces (free, swapon, /proc/swaps) form a triangulated audit trail: even if one source is misleading, the other two confirm. On the exam, when a question asks "show that swap is active," answer with whichever single command is most concise — `swapon --show` — but in production, the discipline is to capture multiple sources because surface inconsistency (e.g., `free` shows swap but `/proc/swaps` is empty) is itself a diagnostic signal.

**Expected output:**

```
               total        used        free      shared  buff/cache   available
Mem:           1.8Gi       415Mi       1.0Gi       8.0Mi       411Mi       1.2Gi
Swap:          512Mi          0B       512Mi
NAME                      TYPE SIZE USED PRIO
/var/tmp/swap-lab120.img file 512M   0B   10
Filename                                Type            Size            Used            Priority
/var/tmp/swap-lab120.img                file            524284          0               10
2c2
< Swap:             0B          0B          0B
---
> Swap:          512Mi          0B       512Mi
1a2
> /var/tmp/swap-lab120.img file 512M   0B   10
```

**Switches**

| Token | Meaning |
|---|---|
| `diff A B` | Compare two files |
| `\|\| true` | Continue on diff exit 1 |
| `tee FILE` | Tee to file + stdout |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Diffs are identical | Swap wasn't activated; rerun Task 4 |
| `diff: logs/before-free.txt: No such file` | Workspace was deleted; rerun Task 1 |

---

### Task 7 — Persist the swap entry in `/etc/fstab` by UUID

**Purpose:** Make the swap area come back automatically on reboot.

```bash
SWAP_UUID=$(sudo blkid -s UUID -o value /var/tmp/swap-lab120.img)
echo "Discovered UUID: $SWAP_UUID"
sudo cp /etc/fstab /etc/fstab.lab120.bak
echo "UUID=${SWAP_UUID} none swap defaults,pri=10 0 0" | sudo tee -a /etc/fstab
sudo tail -2 /etc/fstab
sudo swapoff /var/tmp/swap-lab120.img
sudo swapon -a -v
swapon --show
```

**Human-Readable Breakdown:**
> "Hey shell, capture the UUID into a variable using `blkid -s UUID -o value` — that's the script-friendly form that prints only the UUID. Back up `/etc/fstab` first (always — every fstab edit deserves a backup). Append the swap line using the canonical six-field format: `UUID=… none swap defaults,pri=10 0 0`. Then prove the fstab line works *now* without rebooting: turn the swap off, run `swapon -a` which re-reads fstab and activates every swap entry, and verify it's back."

**Reading it left to right:**
- `blkid -s UUID -o value FILE` → "**s**how only UUID; output as **value** (no `KEY=`)."
- `cp /etc/fstab /etc/fstab.lab120.bak` → "always back up before editing."
- `echo … | sudo tee -a` → "append to a root-owned file via `tee -a`. `sudo echo >>` does **not** work because the redirect runs as your user."
- `UUID=… none swap defaults,pri=10 0 0` → "six fields: spec, mountpoint (swap doesn't mount, so `none`), fstype, options, dump, pass."
- `swapon -a -v` → "**a**ll entries in fstab; **v**erbose."

**The story:** Persistence is what separates "I added swap" from "the swap survives a reboot." Editing `/etc/fstab` is mandatory for the persistent half; using **UUID** instead of the path makes the entry robust against filename changes. The two zeros at the end matter — the fifth field is the `dump(8)` flag (always 0 for swap), and the sixth is the fsck pass order (0 for swap, since swap isn't a filesystem). The `swapon -a -v` round-trip is the exam-day proof that your fstab line is **correct now** — if it activates without an error, you can be confident the next reboot will too.

**Expected output:**

```
Discovered UUID: 2c8f3d10-1c2a-4e9f-9b6e-1a7b3c0d4e5f
UUID=2c8f3d10-1c2a-4e9f-9b6e-1a7b3c0d4e5f none swap defaults,pri=10 0 0
# Created by anaconda
UUID=2c8f3d10-1c2a-4e9f-9b6e-1a7b3c0d4e5f none swap defaults,pri=10 0 0
swapon: /var/tmp/swap-lab120.img: found signature [pagesize=4096, signature=swap]
swapon: /var/tmp/swap-lab120.img: pagesize=4096, swapsize=536870912, devsize=536870912
NAME                      TYPE SIZE USED PRIO
/var/tmp/swap-lab120.img file 512M   0B   10
```

**Switches**

| Token | Meaning |
|---|---|
| `blkid -s UUID -o value` | UUID only, no key prefix |
| `tee -a FILE` | Append via privileged write |
| `swapon -a -v` | Activate fstab entries, verbose |
| `pri=N` (fstab option) | Set priority via fstab |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `swapon -a` says "ignoring" your line | Field count wrong; check it has 6 whitespace-separated fields |
| `Permission denied` editing fstab | `sudo` the `tee -a`, not the `echo` |
| Wrong UUID copied | Re-run `blkid -s UUID -o value FILE` to refresh |

---

### Task 8 — Validate fstab syntax without rebooting

**Purpose:** Prove the fstab line is syntactically valid and would survive a reboot.

```bash
sudo systemctl daemon-reload
grep -E '^(UUID|/dev|LABEL).*swap' /etc/fstab
sudo swapoff -a
sudo swapon -a -v
swapon --show
free -h | grep -i swap
```

**Human-Readable Breakdown:**
> "Hey systemd, re-read unit files (which includes the auto-generated `.swap` units derived from `/etc/fstab` swap entries). Then grep the swap-relevant lines from fstab so I can eyeball the syntax. Drain all swap with `swapoff -a`, re-activate every fstab entry with `swapon -a -v`, and confirm via `swapon --show` and `free -h` that the area is back online. If this sequence works, a reboot would do the same."

**Reading it left to right:**
- `systemctl daemon-reload` → "tells systemd to rescan fstab and regenerate `.swap` units."
- `grep -E '^(UUID|/dev|LABEL).*swap'` → "extended-regex match for fstab swap lines."
- `swapoff -a` → "deactivate everything; clears the slate."
- `swapon -a -v` → "reactivate everything in fstab; verbose mode prints each line as it's processed."

**The story:** A reboot is expensive and risky on a production box, so the exam-day trick is the **`swapoff -a` → `swapon -a -v`** round-trip. It exercises the exact code path that a reboot would, without the wait. If the fstab line is broken (wrong UUID, missing field, typo in `swap`), `swapon -a` will say so loudly with the offending line in the error message. `systemctl daemon-reload` is the systemd-era addition: modern RHEL turns fstab swap entries into `.swap` units under the hood, so a daemon-reload is the cleanest way to ensure systemd's view matches the file on disk.

**Expected output:**

```
UUID=2c8f3d10-1c2a-4e9f-9b6e-1a7b3c0d4e5f none swap defaults,pri=10 0 0
swapon: /var/tmp/swap-lab120.img: found signature [pagesize=4096, signature=swap]
swapon: /var/tmp/swap-lab120.img: pagesize=4096, swapsize=536870912, devsize=536870912
NAME                      TYPE SIZE USED PRIO
/var/tmp/swap-lab120.img file 512M   0B   10
Swap:          512Mi          0B       512Mi
```

**Switches**

| Token | Meaning |
|---|---|
| `systemctl daemon-reload` | Rescan unit files and fstab |
| `grep -E PATTERN` | Extended-regex grep |
| `swapoff -a` | Deactivate all swap |
| `swapon -a -v` | Activate all fstab swap; verbose |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `swapon: /etc/fstab: parse error` | Field count wrong; rerun Task 7 carefully |
| `swapon: cannot find UUID` | UUID changed (re-`mkswap`'d the file); refresh via `blkid` |
| `daemon-reload` warns about expired unit | Reboot OR `systemctl reset-failed`; non-fatal |

---

### Task 9 — Inspect dynamic memory pressure with `vmstat` and `/proc/meminfo`

**Purpose:** Tie what you built to real-world observability — show *where* you'd watch for swap activity.

```bash
vmstat 1 3
grep -i swap /proc/meminfo
cat /proc/sys/vm/swappiness
sudo sysctl vm.swappiness
sar -S 1 3 2>/dev/null || echo "sar not installed; sysstat package optional"
```

**Human-Readable Breakdown:**
> "Hey kernel, sample memory and IO statistics every second for 3 seconds with `vmstat`. The `si`/`so` columns are swap-in and swap-out pages per second — they should be 0 on a quiet box. Then grep `/proc/meminfo` for swap-related lines (SwapTotal, SwapFree, SwapCached). Read the `vm.swappiness` knob, which controls how aggressively the kernel reaches for swap (0=never, 100=eagerly; default 60 on RHEL). Optionally, `sar -S` from the `sysstat` package gives historical swap stats — useful in post-incident review."

**Reading it left to right:**
- `vmstat 1 3` → "**v**irtual-**m**emory **stat**istics; sample every 1 second, 3 times."
- `/proc/meminfo` → "every kernel memory counter, including swap totals."
- `vm.swappiness` → "sysctl knob; controls kswapd aggressiveness."
- `sar -S` → "**s**ystem **a**ctivity **r**eporter; **S**wap activity."

**The story:** Building swap is half the job; *watching* it is the other half. `vmstat`'s `si`/`so` columns (swap-in/out in pages/sec) are the single most useful metric: when they're nonzero, the system is paging — sustained `so > 0` is a "you need more RAM or fewer processes" signal. `swappiness=60` (RHEL default) means the kernel will reclaim swap before draining the page cache; SRE teams often lower this to `10` on database servers (page cache is precious) and raise it to `100` on desktops (responsiveness over throughput). On the RHCE Ansible side, this is a one-line `ansible.posix.sysctl` task — but knowing what the knob *does* is what makes you choose the right value.

**Expected output:**

```
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0      0 1052848   2256 421560    0    0     8    14   62  117  1  1 98  0  0
 0  0      0 1052724   2256 421560    0    0     0     0   54  101  0  0 100 0  0
 0  0      0 1052724   2256 421560    0    0     0     0   48   89  0  0 100 0  0
SwapCached:            0 kB
SwapTotal:        524284 kB
SwapFree:         524284 kB
60
vm.swappiness = 60
```

**Switches**

| Token | Meaning |
|---|---|
| `vmstat INT N` | Sample every INT sec, N times |
| `si` / `so` (vmstat) | Swap-in / swap-out pages/sec |
| `/proc/meminfo` | All kernel memory counters |
| `vm.swappiness` | 0..100; default 60 on RHEL |
| `sar -S` | Historical swap stats |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `sar: command not found` | `sudo dnf install -y sysstat` (then `systemctl enable --now sysstat`) |
| `vmstat` shows huge `so` | Real memory pressure; lab VM is undersized or has a memory leak |
| `swappiness=60` feels too eager | `sudo sysctl -w vm.swappiness=10`; persist with a file in `/etc/sysctl.d/` |

---

### Task 10 — Capstone: enable → verify → persist → drain → delete

**Task statement:** *"Verify the swap area is active and persistent, then completely reverse every change: remove the fstab line, deactivate the swap, delete the file, and confirm the system is bit-for-bit back to its pre-lab state."*

```bash
swapon --show
grep -E 'swap-lab120|lab120swap' /etc/fstab
sudo swapoff /var/tmp/swap-lab120.img
swapon --show
sudo cp /etc/fstab /etc/fstab.lab120.before-cleanup
sudo sed -i.lab120-removed '/swap-lab120/d;/lab120swap/d' /etc/fstab
sudo grep -E 'swap-lab120|lab120swap' /etc/fstab || echo "fstab line removed"
sudo rm -fv /var/tmp/swap-lab120.img
ls /var/tmp/swap-lab120.img 2>/dev/null || echo "swap file deleted"
free -h
swapon --show
sudo swapon -a -v
cd ~
rm -rfv ~/swap-lab
ls ~/swap-lab 2>/dev/null || echo "lab workspace removed"

cat <<'YAML'
- name: Provision a 512 MB file-backed swap (Ansible equivalent)
  hosts: lab_vm
  become: true
  tasks:
    - name: Allocate swap file
      ansible.builtin.command:
        cmd: fallocate -l 512M /var/tmp/swap-lab120.img
        creates: /var/tmp/swap-lab120.img
    - name: Restrict permissions
      ansible.builtin.file:
        path: /var/tmp/swap-lab120.img
        mode: '0600'
    - name: Make swap signature
      ansible.builtin.command:
        cmd: mkswap --label lab120swap /var/tmp/swap-lab120.img
      register: mkswap_out
      changed_when: "'Setting up swapspace' in mkswap_out.stdout"
    - name: Persist in fstab and activate
      ansible.posix.mount:
        path: none
        src: /var/tmp/swap-lab120.img
        fstype: swap
        opts: defaults,pri=10
        state: present
    - name: Activate swap now
      ansible.builtin.command: swapon -a
YAML
```

**Human-Readable Breakdown:**
> "Hey shell, this is the cleanup the RHCSA grader will run after your ticket — and it must be **clean**. First, confirm the active state and the fstab line both exist (sanity check). Then drain swap with `swapoff` and verify it's gone from `swapon --show`. Back up fstab one more time, then surgically remove every line matching `swap-lab120` or `lab120swap` (the `-i.lab120-removed` flag tells sed to write a `.lab120-removed` backup automatically). Confirm the line is gone. Delete the file. Confirm the file is gone. Run `swapon -a -v` one last time to prove that no orphan fstab line tries to bring back a missing file. Tear down the workspace. Print the Ansible-equivalent playbook so any teammate can reproduce the **forward** path on a fresh VM."

**Reading it left to right:**

| Block | What it does |
|---|---|
| `swapon --show` + `grep fstab` | Sanity check that lab is in known good state before teardown |
| `swapoff /var/tmp/swap-lab120.img` | Detach from kernel; pages read back into RAM |
| `sed -i.lab120-removed '/PATTERN/d' /etc/fstab` | In-place delete of matching lines; auto-backup with `.lab120-removed` suffix |
| `rm -fv FILE` | Remove file; `-f` skip prompts, `-v` verbose |
| `swapon -a -v` (final) | Proves no dangling fstab line — must succeed silently |
| Heredoc YAML | The same lab in Ansible form |
| `rm -rfv ~/swap-lab` | Tear down the workspace |

**The story:** The **order of teardown matters more than the order of setup**. Deleting the file before removing the fstab line means the next reboot fails the boot at the swap-mount step (systemd's auto-generated `.swap` unit goes into a failed state, sometimes blocking multi-user.target). The correct order is the mirror image of setup: **off → fstab line → file**, which is exactly what this task encodes. The Ansible block shows the forward path in declarative form — `ansible.posix.mount` handles the fstab line, `swapon -a` activates. In production, this whole sequence becomes a single playbook run. The sed `-i.lab120-removed` suffix is a one-character safety net: if you delete the wrong line, the original is one `mv` away.

**Expected output:**

```
NAME                      TYPE SIZE USED PRIO
/var/tmp/swap-lab120.img file 512M   0B   10
UUID=2c8f3d10-1c2a-4e9f-9b6e-1a7b3c0d4e5f none swap defaults,pri=10 0 0
NAME TYPE SIZE USED PRIO
fstab line removed
removed '/var/tmp/swap-lab120.img'
swap file deleted
               total        used        free      shared  buff/cache   available
Mem:           1.8Gi       415Mi       1.0Gi       8.0Mi       411Mi       1.2Gi
Swap:             0B          0B          0B
NAME TYPE SIZE USED PRIO
removed '/home/ec2-user/swap-lab/logs/after-free.txt'
removed directory '/home/ec2-user/swap-lab/logs'
removed directory '/home/ec2-user/swap-lab/scratch'
removed directory '/home/ec2-user/swap-lab'
lab workspace removed
```

**Switches**

| Token | Meaning |
|---|---|
| `sed -i.SUFFIX 'CMD'` | In-place edit with auto-backup |
| `/PATTERN/d` (sed) | Delete lines matching PATTERN |
| `rm -fv FILE` | Force, verbose remove |
| `swapoff FILE` / `swapoff -a` | Single / all swap deactivation |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `swapoff: cannot deactivate: Cannot allocate memory` | RAM too full to absorb pages; reboot the VM (acceptable for a teardown) |
| `swapon -a` re-activates the file you just deleted | fstab line not removed; check `grep` again |
| `sed: -i may not be used with stdin` | Forgot the file argument; ensure `/etc/fstab` is the last token |
| Backup `.lab120-removed` file remains | Optional: `sudo rm /etc/fstab.lab120-removed` after confirming success |

---

## ✅ Lab Checklist (10 Tasks)

- [ ] 01 Snapshot baseline with `free -h`, `swapon --show`, `cat /proc/swaps`, `df -h /var/tmp`
- [ ] 02 Create `/var/tmp/swap-lab120.img` with `fallocate -l 512M` and `chmod 600`
- [ ] 03 Run `mkswap --label lab120swap` and verify with `blkid` and `swaplabel`
- [ ] 04 Activate with `swapon`; confirm via three surfaces
- [ ] 05 Re-activate with `-p 10`; verify `PRIO` column
- [ ] 06 Capture after-state and `diff` against the baseline
- [ ] 07 Persist in `/etc/fstab` by UUID; verify with `swapoff -a` + `swapon -a -v`
- [ ] 08 Validate via `systemctl daemon-reload` + fstab round-trip
- [ ] 09 Inspect with `vmstat 1 3`, `/proc/meminfo`, `vm.swappiness`
- [ ] 10 Capstone: drain → remove fstab line → delete file → cleanup workspace

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Skipped `chmod 600` on the swap file | `swapon: insecure permissions` warning | `chmod 600 FILE` and rerun |
| Edited fstab path-only (no UUID) | Works until file is renamed/moved | Use `UUID=` from `blkid -s UUID -o value` |
| Used `sudo echo … >> /etc/fstab` | `Permission denied` | `echo … \| sudo tee -a /etc/fstab` |
| Deleted file before removing fstab line | Next reboot fails swap mount | Always teardown: off → fstab → file |
| `dd if=/dev/zero count=512` (no `bs=`) | 512-byte file, not 512 MB | `bs=1M count=512` or use `fallocate -l 512M` |
| `mkswap` skipped | `swapon: read swap header failed` | Run `mkswap` before `swapon` |
| Mixed up priorities | "Higher PRIO" used first; default is negative | `swapon -p N` where N > 0 |
| Lab swap on `/tmp` | Vanishes on some reboots | Use `/var/tmp` (persistent) |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Memorize the four-command sequence: `fallocate → chmod 600 → mkswap → swapon`. Then the fstab line by UUID.
- Practice the capstone (Task 10) until you can perform it in 90 seconds without errors.

**RHCE candidate**
- `ansible.posix.mount` with `fstype=swap` and `state=present` is the idempotent equivalent of the fstab line; pair with an `ansible.builtin.command` for `mkswap` (gated by `creates:`).

**SRE / Platform**
- Add a small file-backed swap on stateless workers as a stop-gap during an OOM-kill incident; right-size and remove afterwards.
- Lower `vm.swappiness` to 10 on database servers; preserve page cache.

**DevOps**
- CI runners that compile or run integration tests benefit from 1–2 GB of swap; bake it into the image so every runner starts equivalent.

**AI / MLOps**
- Trainers with large CPU dataloaders can spike to OOM during shuffle phases; a 2–4 GB swap on the lab box keeps the job alive long enough to checkpoint.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| LVM Initialize Physical Volumes (Lab 121) | Same `/dev/vdb` style scratch disk; pvcreate vs mkswap are siblings |
| LVM Display Physical Volumes (Lab 122) | The inspection toolkit (`pvs`, `pvdisplay`) mirrors swap inspection (`swapon --show`, `/proc/swaps`) |
| Inspect Filesystems | `/proc/swaps` vs `/proc/mounts` are sibling kernel interfaces |
| Configure Persistent Journal Logs | Same persistence story: ephemeral by default → durable after intentional action |
| Display Partition Tables | Where `/dev/vdb2` would come from if you chose partition-backed swap |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
