# General idea

OrioleDB implements copy-on-write checkpoints.  The idea of branching is that we can keep checkpoints for longer period than needed for recovery.  When one creates a branch, it works like pg_basebackup, but skips OrioleDB data files.  Instead of copying OrioleDB data files, it starts "holding" the current checkpoint for branch.  The new database cluster copy will have a reference to the parent branch (or multiple branches for nested branching).

We should reserve few bits for branch number in tree downlinks.  This way we will distinguish where to read to referenced block from. Updated downlinks will reference the current branch.

"Holding" checkpoint basically means following.

1. Prevent file extents belonging to given checkpoint from being reused.
2. Prevent deletion of relfilenodes existed in the given checkpoint.

Once checkpoint is "released" we should both start reuing free extents from "released" checkpoint and delete unreferenced relfilenodes.