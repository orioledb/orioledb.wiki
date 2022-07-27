Should be based on the OrioleDB sequential scan `contrib/orioledb/src/btree/scan.c`.  The original scan algorithm looks as following.

1. Scan all the internal pages with level == 1. The total amount of internal pages are expected to be small. So, it should be OK to scan them in logical order.
    1. Immediately scan children's leaves and return their contents.
    2. Edge cases are handled using iterators. They are expected to be very rare.
    3. Collect on-disk downlinks into an array together with CSN at the moment of the corresponding internal page read.
2. Ascending sort array of downlinks providing as sequential access pattern as possible.
3. Scan sorted downlink and apply the corresponding CSN.

The parallel scan should work as follows.

1. The shared state contains two internal pages of level == 1 and positions inside them. The first worker touching the shared memory becomes the leader. It does regular worker job, but also has some additional responsibilities. The shared state also contains queues from regular workers to the leader. Workers handle them as follows.
    1. If at least one of the pages is finished (or not yet loaded), there are more pages (the rightmost page is not yet reached), and no other worker is loading pages now, load the next page.
    2. Otherwise, iterate one item of the internal page. Handle the results similar to the regular scan described above. Return the tuples of in-memory leaf pages. Put on-disk downlinks to the queues.
2. While workers scan internal pages and in-memory leaf pages (step 1), the leader process also gathers on-disk downlinks into an in-memory array.
3. When workers finish step 1, the leader sorts the downlinks array and publishes it into DSA.
4. Workers scan on-disk downlinks from the DSA array (an array index is an atomic variable) and return the tuples.
