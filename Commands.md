# Running MMseqs2 Commands with pymmseqs

This page covers the `pymmseqs.commands` module, which provides Python wrappers for commonly used MMseqs2 commands, exposing only the most frequently adjusted parameters for simplicity.

## Introduction

The `pymmseqs.commands` module allows you to execute MMseqs2 commands directly from Python, streamlining workflows for sequence analysis.

## Important Things to Know

- **Paths**: All file paths are relative to the parent directory of your Python script.
- **Parameters**: You can tweak common parameters; others use MMseqs2 defaults. For full customization, see [Advanced Configuration](Advanced-Configuration).
- **Output Messages**: After running a command, the terminal displays:
  ```
  -------------------- Running a mmseqs2 command --------------------
  ✓ Detailed execution log has been saved
  ✓ <Command> completed successfully
    Results saved to: <path_to_Command_results>
  ```
- **Logs**: Detailed execution logs are saved in the `logs` directory within your output path’s parent directory.

## Available Commands

### createdb

**Description**: Creates an MMseqs2 database from a FASTA file.

**Usage**:

```python
from pymmseqs.commands import createdb

my_db = createdb(
    fasta_file="data/example.fasta",
    sequence_db="output/example_db"
)
```

**Optional Parameters**:

- `shuffle`: bool = True
- `compressed`: bool = False
- `createdb_mode`: int = 0
- `dbtype`: int = 0

**Output**: Returns a `CreateDBParser` object. See [Parsing MMseqs2 Output](Parsing-MMseqs2-Output#createdbparser) for details.

**Example**: [createdb_ex.py](https://github.com/user/repo/blob/main/examples/commands_module/createdb_ex.py) *(Update with actual repo link)*

---

### easy_cluster

**Description**: Clusters sequences from a FASTA file.

**Usage**:

```python
from pymmseqs.commands import easy_cluster

cluster_result = easy_cluster(
    fasta_files="data/example.fasta",
    cluster_prefix="output/example_clusters",
    tmp_dir="output/tmp"
)
```

**Optional Parameters**:

- `min_seq_id`: float = 0.0
- `s`: float = 4.0
- `c`: float = 0.8
- `cov_mode`: int = 0
- `e`: float = 0.001
- `cluster_mode`: int = 0

**Output**: Returns an `EasyClusterParser` object. See [Parsing MMseqs2 Output](Parsing-MMseqs2-Output#easyclusterparser) for details.

**Example**: [easy_cluster_ex.py](https://github.com/user/repo/blob/main/examples/commands_module/easy_cluster_ex.py) *(Update with actual repo link)*

---

### search

**Description**: Searches a query database against a target database.

**Usage**:

```python
from pymmseqs.commands import search

search_result = search(
    query_db="query_db",
    target_db="target_db",
    alignment_db="output/search_db",
    tmp_dir="output/tmp"
)
```

**Optional Parameters**:

- `s`: float = 5.7
- `e`: float = 0.001
- `min_seq_id`: float = 0.0
- `c`: float = 0.0
- `cov_mode`: int = 0
- `a`: bool = False
- `max_seqs`: int = 300
- `threads`: int = 14
- `compressed`: bool = False

**Output**: Returns a `SearchParser` object. See [Parsing MMseqs2 Output](Parsing-MMseqs2-Output#searchparser) for details.

**Example**: [search_ex.py](https://github.com/user/repo/blob/main/examples/commands_module/search_ex.py) *(Update with actual repo link)*

---

### easy_search

**Description**: Performs a search directly using FASTA files.

**Usage**:

```python
from pymmseqs.commands import easy_search

search_result = easy_search(
    query_fasta="query.fasta",
    target_fasta_or_db="target.fasta",
    alignment_file="output/search_results.m8",
    tmp_dir="output/tmp"
)
```

**Optional Parameters**:

- `s`: float = 5.7
- `e`: float = 0.001
- `min_seq_id`: float = 0.0
- `c`: float = 0.0
- `max_seqs`: int = 300

**Output**: Returns an `EasySearchParser` object. See [Parsing MMseqs2 Output](Parsing-MMseqs2-Output#easysearchparser) for details.

**Example**: [easy_search_ex.py](https://github.com/user/repo/blob/main/examples/commands_module/easy_search_ex.py) *(Update with actual repo link)*
