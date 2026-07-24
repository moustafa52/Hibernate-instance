# AWS EC2 Notes — Instance Types, Lifecycle & Hibernate

> Personal study notes covering EC2 instance families, naming convention, instance lifecycle, billing behavior, and a hands-on lab for **EC2 Hibernate**.

---

## Table of Contents

- [1. Why Does AWS Have So Many Instance Types?](#1-why-does-aws-have-so-many-instance-types)
- [2. EC2 Instance Families](#2-ec2-instance-families)
  - [2.1 General Purpose](#21-general-purpose)
  - [2.2 Compute Optimized](#22-compute-optimized)
  - [2.3 Memory Optimized](#23-memory-optimized)
  - [2.4 Storage Optimized](#24-storage-optimized)
  - [2.5 Accelerated Computing](#25-accelerated-computing)
- [3. Instance Naming Convention](#3-instance-naming-convention)
- [4. Amazon Machine Image (AMI)](#4-amazon-machine-image-ami)
- [5. EC2 Instance Lifecycle](#5-ec2-instance-lifecycle)
- [6. Billing — When Do You Actually Pay?](#6-billing--when-do-you-actually-pay)
- [7. EC2 Hibernate — Concept](#7-ec2-hibernate--concept)
- [8. Hands-On Lab: Enabling & Testing Hibernate](#8-hands-on-lab-enabling--testing-hibernate)
- [9. Key Takeaways / Corrections](#9-key-takeaways--corrections)

---

## 1. Why Does AWS Have So Many Instance Types?

Not every workload has the same resource needs:

- A **web server** doesn't need huge RAM.
- A **database** often needs a lot of RAM.
- **Video rendering** needs strong CPU.
- **Machine learning** needs GPU.

That's why AWS groups EC2 instances into **Families**, each optimized for a different balance of CPU, memory, storage speed, or GPU.

---

## 2. EC2 Instance Families

### 2.1 General Purpose

**Families:** `T`, `M`, `A`, and Mac instances (e.g. `t2.micro`, `t3.micro`, `m5.large`)

**Characteristic:** A **balance** between CPU and memory — no side is heavily favored over the other.

**Use cases:**
- Web servers (Apache, Nginx, IIS)
- Small/medium databases (MySQL, PostgreSQL, SQL Server)
- Application servers (Java, .NET, Node.js, Python)
- Distributed data stores (Redis Cluster, Cassandra, MongoDB Cluster)

**Burstable Performance (T family only):**

> Correction: this feature is **Burstable CPU Performance**, not "burstable bandwidth."

- The instance has a baseline CPU performance level (e.g. 20%).
- When usage stays below the baseline, AWS accumulates **CPU Credits**.
- When traffic spikes and you need to burst above the baseline (even up to 100%), AWS lets you use those saved credits.
- Once credits run out, performance drops back to the baseline.

> Note: CPU Credits/bursting is a feature of the **T family specifically**, not all General Purpose instances (e.g. `M` family instances are General Purpose but are not burstable).

---

### 2.2 Compute Optimized

**Families:** `C` (e.g. `c5.large`, `c6i.large`)

**Characteristic:** High CPU power; memory is present but not the focus.

**Use cases:**
- Batch processing
- Media processing / transcoding (e.g. converting 4K → 1080p/720p)
- High Performance Computing (HPC)
- Scientific modeling / simulation
- Gaming servers
- Ad-serving engines

---

### 2.3 Memory Optimized

**Families:** `R`, `X`, `z1d`, High Memory instances

**Characteristic:** Large RAM; opposite of Compute Optimized.

**Use cases:**
- High-performance databases (e.g. SAP HANA)
- In-memory databases (Redis, Memcached) — RAM access is far faster than disk
- Distributed/web-scale caches
- Big data processing (Hadoop, Spark)
- Electronic Design Automation (EDA)
- Real-time analytics on large datasets

---

### 2.4 Storage Optimized

**Families:** `I`, `D`, `H`

**Characteristic:** High storage **performance** — high IOPS and low latency (**not** simply "more storage space").

**Use cases:**
- NoSQL databases (Cassandra, MongoDB)
- Data warehouses / analytical databases
- Log processing
- Massive parallel processing (MapReduce, Hadoop)
- Any workload needing constant high-speed read/write

---

### 2.5 Accelerated Computing

**Families:** `P`, `G`, `F`, `VT` (GPU / FPGA / ASIC based)

**Use cases:**
- Machine learning / deep learning
- Graphics rendering, 3D rendering
- Real-time video processing / game streaming
- Genomics
- Financial analysis
- Big data analysis

---

### Quick Mental Map

| Need | Family Type |
|---|---|
| Balanced CPU/RAM | General Purpose |
| Strong CPU | Compute Optimized |
| Large RAM | Memory Optimized |
| High IOPS / low latency disk | Storage Optimized |
| GPU / Hardware acceleration | Accelerated Computing |

You don't need to memorize every use case — understand the *purpose* of each family, then match it against your workload's requirements (CPU, RAM, IOPS) and cost.

> Instance families and generations evolve constantly — always check the [AWS documentation](https://aws.amazon.com/ec2/instance-types/) for the latest offerings.

---

## 3. Instance Naming Convention

Example: `t2.micro` or `m5.large`

```
   m        5        large
   │        │          │
Family   Generation    Size
(type)  (increases   (nano → micro → small → medium →
         with each    large → xlarge → 2xlarge → 4xlarge →
         hardware     8xlarge → 16xlarge → 32xlarge, varies
         refresh)     by family)
```

- **Family letter** (`T`, `M`, `C`, `R`, `I`, `P`, `G`...) → tells you the category (General Purpose, Compute Optimized, etc.)
- **Generation number** → higher number = newer hardware/generation (e.g. `m4` → `m5` → `m6` → `m7`)
- **Size** → scales the resources up or down within the same family/generation

---

## 4. Amazon Machine Image (AMI)

An **AMI** is a template used to launch an EC2 instance. It includes:

- The operating system (Linux, Windows, etc.)
- Pre-installed software/packages
- Configuration settings
- Sometimes ready-made applications

When you launch an instance, you select an AMI (e.g. **Amazon Linux 2**, Ubuntu) which becomes the base of your instance's root volume.

---

## 5. EC2 Instance Lifecycle

```
                ┌────────────┐
   Launch ───▶  │  Pending   │
                └─────┬──────┘
                      ▼
                ┌────────────┐
        ┌──────▶│  Running   │◀──────┐
        │       └─────┬──────┘       │
        │             │              │
   Reboot        Stop / Hibernate    │
        │             │              │
        │             ▼              │
        │       ┌────────────┐       │
        │       │  Stopping  │       │
        │       └─────┬──────┘       │
        │             ▼              │
        │       ┌────────────┐       │
        │       │  Stopped   │       │
        │       └─────┬──────┘       │
        │             │  Start       │
        │             └──────────────┘
        │
        ▼ Terminate
  ┌───────────────┐      ┌────────────┐
  │ Shutting-down │ ───▶ │ Terminated │
  └───────────────┘      └────────────┘
```

- **Pending** — AWS is provisioning the VM, network, and storage; instance is not usable yet.
- **Running** — Normal operating state.
- **Rebooting** — Instance restarts but is still considered "running"; instance ID, EBS volumes, and private IP are preserved.
- **Stopping → Stopped** — Only available for instances with an **EBS root volume** (not Instance Store).
- **Shutting-down → Terminated** — Instance is permanently removed.

> **Instance Store limitation:** An instance whose root volume is **Instance Store** (physical host storage) **cannot** be stopped or hibernated — `Stop` would wipe all its data, since Instance Store is ephemeral. It can only be terminated.

---

## 6. Billing — When Do You Actually Pay?

| State | Billed? |
|---|---|
| Running | ✅ Yes |
| Rebooting | ✅ Yes |
| Stopping (in transition, before fully stopped) | ✅ Yes |
| Stopped | ❌ No (compute) |
| Pending | Practically no separate charge — billing effectively starts once the instance begins running |
| Shutting-down | ❌ No (compute) |
| Terminated | ❌ No |

**Important:** Even when the instance itself isn't billed, you may still be charged for:
- **EBS volumes** attached to it
- **Elastic IP** addresses (depending on association/usage)
- **Snapshots**

---

## 7. EC2 Hibernate — Concept

Normally, `Stop` wipes the contents of RAM — all running processes and application state are lost, and the next `Start` boots from scratch.

**Hibernate** instead:
1. Saves the entire **RAM content** onto the **root EBS volume** (not the data volume).
2. Puts the instance into `Stopping` → `Stopped`.
3. On the next `Start`, the saved RAM content is restored back into memory, and the instance resumes almost exactly where it left off.

**What is preserved during Hibernate:**
- Full RAM content
- Instance ID
- Running processes
- Private IPv4 / IPv6 address
- Root volume and data volumes

**Why use it?**
If an instance takes a long time to boot (many installed packages, heavy application startup, long initialization scripts), Hibernate lets you keep it "pre-warmed" so it comes back online in seconds instead of minutes — like an athlete warming up before stepping onto the field, instead of starting cold.

**Billing note:** You are **not** billed while the instance is fully `Stopped` (including stopped via hibernate), but you **are** billed while it's transitioning through `Stopping`. EBS volumes and Elastic IPs continue to incur their own charges regardless.

---

## 8. Hands-On Lab: Enabling & Testing Hibernate

> Screenshots referenced below were taken during this lab and are stored at:
> `D:\aws course\hibernate instance\images\`
>
> If you keep this README inside `hibernate instance\`, the relative image paths (`images/...`) below will resolve correctly in VS Code / any Markdown viewer.

### Step 1 — Launch a new instance

Go to **EC2 Dashboard → Launch Instance**.

- **Name:** `test` (or any name — it has no functional effect)
- **Instance type:** `t2.micro` / `t3.micro` (small size is enough for this lab, and typically Free-Tier eligible)
- **Key pair:** Not required, since we won't SSH into the instance
- **Security group:** Default is fine — this lab isn't testing networking/firewall rules

### Step 2 — Enable Hibernate in Advanced Details

Scroll down to **Advanced details** → find **Stop – Hibernate behavior**.

![Stop-Hibernate behavior enabled during launch](images/Screenshot%202026-07-24%20030013.png)

- Default value is **Disable**.
- Set it to **Enable**.

> ⚠️ Hibernate **must** be enabled at launch time — it cannot be turned on for an existing instance afterward.

AWS will show a note explaining two requirements:

1. **Enough root volume space** — RAM content gets written to the root EBS volume, so the volume must be large enough to hold it (e.g. this instance has 1 GB RAM and an 8 GB root volume, which is more than sufficient).
2. **Root volume must be encrypted** — to enable hibernation, the root EBS volume must be an **encrypted** volume, because it will temporarily store sensitive in-memory data (open sessions, in-memory credentials, etc.).

To enable encryption: go to the **Storage** section → expand **Advanced** → toggle **Encrypt = Yes** → choose a KMS key (the default **AWS managed key** is fine for this lab).

### Step 3 — Launch the instance

![Successful launch confirmation](images/Screenshot%202026-07-24%20031227.png)

Once launched, AWS confirms with an instance ID, e.g. `i-0537300ec50c9b736`.

### Step 4 — Confirm Hibernate is available

Go to **Instance state → Hibernate instance**.

- Before enabling the setting at launch, this option is **greyed out** (unavailable).
- After launching with Hibernate enabled + encrypted root volume, the option becomes **selectable**.

> Note: You can't hibernate immediately — the instance must first reach `Running` **and** pass its status checks (2/2). If you try too early, AWS returns an error like *"Retry in a few minutes."*

### Step 5 — Hibernate the instance

Once status checks pass, select **Instance state → Hibernate instance**.

![Instance successfully hibernated and moving to Stopping](images/Screenshot%202026-07-24%20031356.png)

AWS confirms: *"Successfully hibernated the instance."* The instance transitions:

```
Running → Stopping → Stopped
```

This looks like a normal stop in the console, but internally the RAM content has been persisted to the root EBS volume rather than discarded.

### Step 6 — Start the instance again

Select **Instance state → Start instance**.

![Instance restarting after hibernate — Running/Initializing](images/Screenshot%202026-07-24%20031419.png)

Compared to a completely cold boot (which took roughly a minute or more in this lab), restoring from Hibernate came back online in about **20 seconds**, because the saved RAM state is restored directly instead of re-initializing everything from zero.

> Actual timing varies depending on instance type, OS, RAM size, and whether the application itself needs extra time after memory is restored.

### Step 7 — Clean up

Terminate the instance once you're done, so you're not billed for it (or its EBS volume) unnecessarily.

---

## 9. Key Takeaways / Corrections

- **Burstable performance** applies to **CPU**, not "bandwidth," and is specific to the **T family**, not all General Purpose instances.
- **Storage Optimized** means faster storage **performance** (high IOPS, low latency) — not necessarily more storage capacity.
- Instance family letters can change as AWS introduces new generations — understand each family's *purpose* rather than memorizing letters.
- `Pending`, `Stopped`, `Shutting-down`, and `Terminated` states are not billed for compute; `Running`, `Rebooting`, and `Stopping` are.
- Hibernate requirements:
  1. Enabled **at instance launch** (cannot be added later)
  2. Root volume must be **EBS** (not Instance Store)
  3. Root volume must be **encrypted**
  4. Root volume must have enough free space to store the full RAM contents
  5. Instance type / OS must support Hibernate
  6. Instance must be `Running` with passed status checks before you can hibernate it
