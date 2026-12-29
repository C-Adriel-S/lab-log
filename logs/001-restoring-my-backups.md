# Lab Log #001: Proving my backups work
Date: Dec 14, 2026   Area: security

**Goal:** Prove the nightly encrypted backup can actually be restored.

**Why it matters:** A backup you've never restored is just a hope.

**What I did:**
1. Listed the backup snapshots and checked the backup's structure.
2. Restored the latest snapshot into a separate folder, away from the live files.
3. Compared the restored files to the live ones.
4. Ran a full data check that reads every stored piece.
5. Cleaned up the restored copy.

**Proof:** 23,138 files (14.6 GiB) restored in under 6 minutes. The comparison found no differences. The full data check read 161 of 161 pieces with 0 errors.

**Lesson:** Testing a restore took about 6 minutes. Skipping it could have cost everything.

**Next:** Lab Log #002, who can reach my monitoring dashboard.
