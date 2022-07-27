Should be based on the OrioleDB sequential scan `contrib/orioledb/src/btree/scan.c`.  The original scan algorithm looks as following.

1. Scan all the internal pages with level == 1.  Total amount of internal pages is expected to be small.  So, it should be OK toscan them in logical order.
  1.1. Immediately scan children leafs and return their contents.
  1.2. Edge cases are handled using iterators.  They expected to be very rare.
1.3. Collect on-disk downlinks into array algogether with CSN
     at the moment of corresponding internal page read.
2. Ascedingly sort array of downlinks providing as sequential access pattern as possible.
3. Scan sorted downlink and apply the corresponding CSN.

The parallel scan should work as following.

1. Shared state contains two internal pages of level == 1 and positions inside them. The first worker touching the shared memory becomes the leader. It does regular worker job, but also has some additional responsibilities. Shared state also contains queues from regular workers to the leader. Workers handle them as following.
  1.1. If at least one of the pages is finished (or not yet loaded), there is more pages (rightmost page is not yet reached), and no other worker is loading pages now, load the next page.
  1.2. Otherwise, iterate one item of internal page. Handle the results similar to regular scan described above. Return the tuples of in-memory leaf pages. Put on-disk downlinks to the queues.
2. While workers scans internal pages and in-memory leaf pages (step 1), leader process also gathers on-disk downlinks into an in-memory array.
3. When workers finishes step 1, leader sorts downlinks array and publish it into DSA.
4. Workers scan on-disk downlinks from DSA array (an array index is atomic variable) and return the tuples.
