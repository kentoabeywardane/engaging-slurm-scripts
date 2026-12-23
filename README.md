# engaging-slurm-scripts

Small Slurm helpers for checking free GPUs, free CPUs and your own jobs on MIT's Engaging cluster.

| Script | What it shows |
|--------|---------------|
| `fgpu` | Free GPUs, as a summary by partition or node by node for one GPU type |
| `fcpu` | Free CPUs in a partition |
| `sq`   | Your jobs: name, state, runtime, CPUs, GPUs, node or pending reason, QOS |
| `myq`  | Your jobs, with start time, memory and node features |

## Setup

```bash
git clone https://github.com/kentoabeywardane/engaging-slurm-scripts.git ~/scripts
echo 'export PATH=$HOME/scripts:$PATH' >> ~/.bashrc
```

Requires Bash, GNU awk and the Slurm client commands.

## fgpu

```bash
fgpu                      # summary of every GPU type, by partition
fgpu h200                 # each H200 node in mit_preemptable (the default)
fgpu l40s mit_normal_gpu  # each L40S node in another partition
```

| Flag | Effect |
|------|--------|
| `--filter` | Only show nodes (or summary rows) with free GPUs |
| `--loose`  | Also count idle GPUs on drained, down, reserved or planned nodes |
| `--gres`   | Count idle GPUs even if the node lacks the CPUs or memory to use them |
| `--help`   | Show usage |

Reading the output:

- `3/24 free`: GPUs you could use now, out of the total.
- `+N preempt`: extra GPUs available by preempting lower-priority jobs. Not counted as free.
- `blocked by CPU/mem`, or `idle, no cpu` for a single node: idle GPUs without a proportional share of the node's CPUs and memory left.

Partitions share nodes, so don't add their counts together. To choose which partitions the summary covers, edit `SUMMARY_PARTITIONS` at the top of `fgpu`.

## fcpu

```bash
fcpu             # mit_preemptable (the default)
fcpu mit_normal
```

Prints total free CPUs, counts of free, mixed and full nodes, and a breakdown by node size. Drained and down nodes are not excluded, so the free count can be too high.
