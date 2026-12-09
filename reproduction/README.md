# Search sources for constant-weight code improvements

Each directory contains the source snapshots, starting code, original run manifest, search log, and verification log for one upstream submission. The manifest records the original workspace paths and hashes. Each directory preserves those paths relative to its own root. Compiled artifacts can be rebuilt with the commands below.

The searches use a wall-clock limit, so a replay may explore a different number of moves on another machine. The upstream PRs contain the exact verified record codes.

| Cell | Improvement | Upstream submission |
| --- | ---: | --- |
| A(25,4,6) | 7,951 to 7,954 | [PR #4](https://github.com/DenysPiven/constant-weight-codes/pull/4) |
| A(24,4,5) | 1,930 to 1,932 | [PR #17](https://github.com/DenysPiven/constant-weight-codes/pull/17) |
| A(26,6,11) | 12,723 to 12,724 | [PR #55](https://github.com/DenysPiven/constant-weight-codes/pull/55) |
| A(27,6,9) | 8,325 to 8,326 | [PR #64](https://github.com/DenysPiven/constant-weight-codes/pull/64) |

Run each block from the repository root in a separate shell. The build commands assume a native C compiler and, for the latter two experiments, OpenMP. The two distance-six runs also require Python with NumPy and OR-Tools. Their shared conflict tables use approximately 171 GiB and 99 GiB of RAM, respectively.

## A(25,4,6)

```sh
cd reproduction/a25-4-6
cc -Wall -Wextra -O3 -march=native -o work/hunt_cached_buckets work/hunt_cached_buckets.c
work/hunt_cached_buckets 25 4 6 work/a25-4-6/start.txt work/a25-4-6/buckets-73.txt 150 73
python3 ../../verify.py work/a25-4-6/buckets-73.txt 25 4 6
```

## A(24,4,5)

```sh
cd reproduction/a24-4-5
ln -sf ../../verify.py verify.py
cc -O3 -march=native -fopenmp -Wall -Wextra work/run-tools/hunt_shared.c -o work/run-tools/hunt_shared
bash work/run-tools/shared_search.sh 24 4 5 work/a24-4-5/start.txt work/a24-4-5/shared-best.txt 145 367 12
```

## A(26,6,11)

```sh
cd reproduction/a26-6-11
ln -sf ../../verify.py verify.py
cc -O3 -march=native -fopenmp work/run-tools/hunt_snapshots_shared_slot.c -o work/run-tools/hunt_snapshots_shared_slot
c++ -O3 -march=native -fopenmp -shared -fPIC work/run-tools/dense_blockers.cpp -o work/run-tools/libdense_blockers.so
CWC_SNAPSHOT_BINARY=work/run-tools/hunt_snapshots_shared_slot \
CWC_SNAPSHOT_MERGE_SECONDS=120 CWC_EXPANSION_SECONDS=90 \
bash work/run-tools/snapshot_dense_session.sh 26 6 11 work/a26-6-11/start.txt work/a26-6-11/extended-best.txt 1811 12 7200
```

## A(27,6,9)

The archived result is in `outputs/best.txt`. Verify it from the repository root with `python3 verify.py reproduction/a27-6-9/outputs/best.txt 27 6 9`.

```sh
cd reproduction/a27-6-9
ln -sf ../../verify.py verify.py
cc -O3 -march=native -fopenmp -DCWC_NATIVE_RANKS work/run-tools/hunt_snapshots_rank24.c -o work/run-tools/hunt_snapshots_native32
c++ -O3 -march=native -fopenmp -shared -fPIC work/run-tools/dense_blockers.cpp -o work/run-tools/libdense_blockers.so
CWC_SNAPSHOT_BINARY=work/run-tools/hunt_snapshots_native32 \
CWC_SNAPSHOT_MERGE_SECONDS=120 CWC_EXPANSION_SECONDS=90 \
bash work/run-tools/snapshot_dense_session.sh 27 6 9 work/a27-6-9/start.txt work/a27-6-9/best.txt 2161 12 7200
```
