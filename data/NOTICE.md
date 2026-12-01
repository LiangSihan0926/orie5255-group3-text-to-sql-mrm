# BIRD financial data

`financial.sqlite.gz` is a compressed, byte-for-byte snapshot of the BIRD
development-set `financial` SQLite file bundled with the team's pilot. The
uncompressed SHA-256 is
`d15d89cdb068a202b6f2b99342af44dffc1d52545b39ceaf62efdc0ba570101e`.
The archive also preserves BIRD's column descriptions and the subset of
106 official financial development items. No rows were altered.

BIRD attribution goes to Jinyang Li and the BIRD team. The
[BIRD release page](https://bird-bench.github.io/) lists CC BY-SA 4.0
for the dataset. See the
[Creative Commons license](https://creativecommons.org/licenses/by-sa/4.0/)
and the [BIRD paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/83fc8fab1710363050bbd1d4b8cc0021-Abstract-Datasets_and_Benchmarks.html)
for dataset provenance, including its discussion of upstream sources.
The underlying historical Czech banking data is associated with the
Berka PKDD'99 discovery challenge.

The snapshot includes historical client attributes used in the course
evaluation. The pilot audit reads the saved model responses. The Q177
replay runs the published predictions and their syntax corrections against
the reference queries on the read-only snapshot. A separate comparison
checks reference outputs across four releases for all 106 financial items.
The published comparison files contain aggregate counts and match flags.
