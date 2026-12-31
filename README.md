# Heritage
Native Blood versioned, content-addressed storage foundation. Distinct from
DripDrop (transfer) and Bloodline (synchronization). Reuses DripDrop hashes and
verified receiver; uses no replacement cryptography.

The current in-memory vault stores immutable version records, deduplicates file
content, enforces optimistic expected revisions, imports complete verified
transfers, reads historical versions, and restores old bytes as a new version.
Portable restricted paths, no implicit overwrite on stale revision. 16 MiB/file,
32 MiB distinct bytes, 1024 historical records. No persistence, encryption,
authentication, file export, remote access or cloud deployment yet. Path names
are logical catalog identifiers; a disk adapter must additionally check real
directory topology, symlinks and safe file publication.

Blood 0.0.27: resolve pinned DripDrop dependency with blood pkg lock; blood check;
blood lint; blood test --engine vm. Next: native acceptance, durable transactional
storage using Blood bsqlite/content blob files, integrity checks and backup.
