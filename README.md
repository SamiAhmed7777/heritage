# Heritage
Native Blood versioned, content-addressed storage foundation. Distinct from
DripDrop (transfer) and Bloodline (synchronization). Reuses DripDrop hashes and
verified receiver; uses no replacement cryptography.

The vault stores immutable version records, deduplicates file
content, enforces optimistic expected revisions, imports complete verified
transfers, reads historical versions, and restores old bytes as a new version.
Portable restricted paths, no implicit overwrite on stale revision. 16 MiB/file,
32 MiB distinct bytes, 1024 historical records. Versioned checkpoints encode deduplicated blobs and ordered records, with a SHA256 checksum for accidental corruption, not authentication. Reopen verifies blob digests, sizes, path validity, contiguous versions, and rejects unreferenced blobs.

`checkpoint` / `reopen` are VM-tested. `save_checkpoint` / `load_checkpoint` use upstream atomic rename and bounded no-follow reads, respectively. The filesystem integration test is compiled but could not run without Clang 16+. Use only a trusted private directory and a single writer; permissions depend on umask, parent links are not checked, and atomic rename is not power-loss durability. No encryption, authentication, file export, remote access or cloud deployment yet. Path names
are logical catalog identifiers; a disk adapter must additionally check real
directory topology, symlinks and safe file publication.

Blood 0.0.27: resolve pinned DripDrop dependency with blood pkg lock; blood check;
blood lint; blood test --engine vm. Next: native acceptance, durable transactional
storage using Blood bsqlite/content blob files, fsync/crash recovery, private permissions and backup.
