.. SPDX-License-Identifier: GPL-2.0

Multi-gen LRU on the spes Android 13 kernel
===========================================

Source
------

The generation aging, eviction, tier/refault feedback, memcg LRU, working-set
protection and control interfaces are based on Linux v6.6, commit
``ffc253263a1375a65fa6c9f62a893e9767fbebfa``. The original implementation is
by Yu Zhao and the Linux memory-management contributors.

The spes port adapts muralivijay/kernel_xiaomi_spes at
``9fc1061ec3625a1a3dec729fe08720efdca0018c``. Key changes include the
original 4.19 backport (``f03212b658``), the 6.6 policy update
(``f2d4c122b1``), LRU accounting guards (``cbbc37cedf``) and the minimum TTL
policy (``1ebfb1e03f``).

The accounting guards were dropped again once lru_gen_del_page() accounted the
right generation, so that a new imbalance is reported instead of hidden.

Native interfaces
-----------------

This backport uses the existing ``struct page`` interfaces, linked VMA lists,
per-node LRU locks and mmap read locking. PTE tables remain protected by the
4.19 mmap lock and native PTE mapping/locking protocol. Page flag updates use
the native cmpxchg API. Memory-tier demotion and proactive scan_control fields
are outside this baseline. Ordinary swap and debugfs reclaim remain available.

The 4.19 memcg charge/commit order is retained. The aggregate workingset
counters keep their page cache meaning, so swap refaults only feed the tier
statistics. The active and inactive sizes in memory.stat are derived from the
generation sizes. The per-node memcg LRU is published and removed with the CSS lifetime,
including online, offline, release and soft-limit feedback. The classic LRU
remains selectable with the runtime kill switch or CONFIG_LRU_GEN disabled.
The existing kswapd retry limit still accounts for reclaim without progress.
Memcg reclaim owns a scoped walk state, since the native 4.19 entry point
does not install one. The previous task state is restored on return.

Swap refaults
-------------

Linux 6.6 charges swapin pages before publishing them in swapcache. This kernel
commits the charge in do_swap_page(), after swapcache insertion and readahead.
Eviction tokens are therefore retained in a per-swap-area radix tree until a real
fault has committed the page's charge. This also retains tokens for pages that
were prefetched before the fault. Each token is consumed once, after charging
and before the PTE's swap reference is released.

Tokens cover each base-page slot of a reclaimed compound page. They are removed
before slots are reused and the tree is drained on successful swapoff.
Metadata allocation during eviction is nonblocking and best effort. It never
initiates recursive reclaim. A prefetched page that remains uncharged does not
contribute an eviction token. Refault feedback is counted at the first actual
fault after a speculative swapcache insertion.

Runtime controls on spes
------------------------

The spes defconfig enables multi-gen LRU at boot. Read bit 0 of
``/sys/kernel/mm/lru_gen/enabled`` to check its current state. Save the
mask before a test and restore it afterwards. This build keeps
``min_ttl_ms`` at zero even when userspace writes a positive value.
This avoids invoking the OOM killer for a minimum age target.

See ``Documentation/admin-guide/mm/multigen_lru.rst`` for other controls.
