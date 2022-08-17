1. Allocated shared memory in OrioleDB for prepared transactions (see o_proc_shmem_needs() and o_proc_shmem_init()).
2. Handle XACT_EVENT_PRE_PREPARE and XACT_EVENT_PREPARE undo_xact_callback(): move transaction information into shared memory for prepared transactions, write special WALRecPrepare WAL record for prepare (it should connect oxid to xid like WALRecJointCommit).
3. Add extensibility for twophase_postcommit_callbacks and twophase_postabort_callbacks.
4. Add hooks for twophase_postcommit_callbacks and twophase_postabort_callbacks (do the same thing undo_xact_callback() do for normal transactions).
5. Handle WALRecPrepare during recovery.
6. Write information about prepared transactions into checkpoint xids queue (see all calls for write_to_xids_queue()). 