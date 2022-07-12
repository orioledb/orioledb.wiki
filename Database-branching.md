# General idea

OrioleDB implements copy-on-write checkpoints.  The idea of branching is that we can keep checkpoints for longer period than needed for recovery.  When one creates a branch, it works like pg_basebackup, but skips OrioleDB data files.  Instead of copying OrioleDB data files, it starts "holding" the current checkpoint for branch.  The new database cluster copy will have a reference to the parent branch (or multiple branches for nested branching).

We should reserve few bits for branch number in tree downlinks.  This way we will distinguish where to read to referenced block from. Updated downlinks will reference the current branch.

"Holding" checkpoint basically means following.

1. Prevent file extents belonging to given checkpoint from being reused.
2. Prevent deletion of relfilenodes existed in the given checkpoint.

Once checkpoint is "released" we should both start reuing free extents from "released" checkpoint and delete unreferenced relfilenodes.

# Implementation

## `orioledb_branches` directory

New directory `orioledb_branches` under the PostgreSQL data directory, will contain the information about branches of this database instance.  Each branch is described by separate file containing two lines: the branch path and the checkpoint number.

The contents of `orioledb_branches` directory is read on startup and corresponding checkpoints are held.

## `orioledb_sources` file

This file should be located in the PostgreSQL data directory.  It should contain `n` lines for `n`-th level of branch. Each line contains the path of corresponding parent branch data directory.

## `pg_backup_start_branch(path text)`

The new function `pg_backup_start_branch(path text)` will start the backup as usual, but with following changes:

 * The checkpoint is not released after `pg_backup_stop()`.  The checkpoint is held till branch is released by `pg_branch_release(path text)`.
 * It creates and fsync's the new file in the `orioledb_branches` directory.

## `pg_branch_release(path text)`

This function removes corresponding branch file in the `orioledb_branches` directory.  It also releases the corresponding checkpoint if it becomes unreferenced.

## Downlinks

When block is read using the downlink, it is read from the directory specified in `orioledb_sources` line correspoding to the branch number specified in the downlink.

New block should be written to the current data directory.  The correspoding downlinks hould contain current branch number indicated by the number of lines in `orioledb_sources`.

## Creating a new branch

The algorithm is following.

 * `SELECT pg_backup_start_branch(:branch_dir);`
 *  Copy contents of data directory excepts the `orioledb_data` folder
 * `SELECT pg_backup_stop();`
 * Append to the `orioledb_sources` file a line containing the path to original data dirctory

Probably it's worth to create a command line utility to automate the steps of above.

## Deleting a branch

 * Stop the branch PostgreSQL instance (if it's running)
 * Delete the branch data directory
 * Do `SELECT pg_branch_release(:branch_dir);` on the parent
