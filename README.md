# engaging-slurm-scripts

Small Slurm helpers for checking free GPUs, free CPUs and your own jobs on MIT's Engaging cluster.

| Script | What it shows |
|--------|---------------|
| `fgpu` | Free GPUs by partition or node, plus when busy ones free up and who is queued |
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
fgpu -q ou_cheme_gpu      # when GPUs free up, and who is queued for them
fgpu -q h200 ou_cheme_gpu # the same, for one GPU type
```

| Flag | Effect |
|------|--------|
| `-q`, `--queue` | Chart when GPUs free up and who is waiting (experimental) |
| `--full`   | With `-q`, detailed tables instead of the chart |
| `--filter` | Only show nodes (or summary rows) with free GPUs |
| `--loose`  | Also count idle GPUs on drained, down, reserved or planned nodes |
| `--gres`   | Count idle GPUs even if the node lacks the CPUs or memory to use them |
| `--help`   | Show usage |

### Summary: `fgpu`

![Example fgpu output](docs/fgpu.svg)

- **Bar**: green `█` is free now, cyan `▒` is held by lower-priority jobs you could preempt, gray `░` is busy or unavailable. Any nonzero count gets at least one block.
- `1/72`: GPUs you could use now, out of the total.
- `+N`: extra GPUs available by preempting. Not counted as free.
- `no CPU/mem` (`idle, no cpu` for a single node): idle GPUs without a proportional share of the node's CPUs and memory left.
- `held/down`: idle GPUs on drained, down or reserved nodes, or on nodes Slurm is holding for a queued job (planned).
- `preempt held`: preemptable GPUs on a node held for a queued job.

Partitions share nodes, so don't add their counts together. To choose which partitions the summary covers, edit `SUMMARY_PARTITIONS` at the top of `fgpu`.

### One GPU type: `fgpu h200`

![Example fgpu h200 output](docs/fgpu-h200.svg)

- `Preemptable`: jobs in `mit_preemptable` can't preempt others, so this shows how many GPUs you could get by submitting through each other partition instead. `held` ones are on a node held for a queued job. Partitions with none are left out.
- In a partition that can preempt, such as `fgpu h200 ou_cheme_gpu`, the total and each node show `+N preempt` directly.

### Queue: `fgpu -q ou_cheme_gpu`

![Example fgpu -q ou_cheme_gpu output](docs/fgpu-queue.svg)

- **Timeline (top)**: the quick answer, soonest GPU type first. More green means a shorter wait. It plots the `new job` estimates; all gray means unknown.
- **Free bars**: green is idle, cyan is preemptable (so "free now" includes both), yellow is GPUs whose jobs will have reached their time limit.
- **`queue`**: GPUs wanted, on the same scale. `▶` means more are wanted than the partition has. Jobs held back by user limits or dependencies are left out; `--full` includes them.
- **`new job`**: roughly when a 1-GPU job submitted now would start, behind everyone waiting. It ignores priority, CPU and memory limits, and future submissions.

## fcpu

```bash
fcpu                     # mit_preemptable (the default)
fcpu mit_normal          # another partition
fcpu mit_normal --mem 4  # only CPUs with at least 4 GB of free memory each
```

![Example fcpu output](docs/fcpu.svg)

One row per node size (CPUs per node).

- **Bar**: green `█` is free on empty nodes, yellow `▓` is free on nodes shared with other jobs, cyan `▒` is held by lower-priority jobs you could preempt, magenta `▒` is planned, gray `░` is busy or down.
- `+N`: extra CPUs available by preempting. Not counted as free. Approximate for multi-node jobs.
- `planned`: idle, but held for a queued job. A job short enough to finish first may still fit. Not counted as free.
- `biggest`: the most free CPUs on any one node.
- `--mem GB`: filters out CPUs with less than this much free memory each. The default, 1, is about what Slurm gives a job that sets no memory.
