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

Output is colored in the terminal. The examples below are plain text.

### Summary: `fgpu`

```
pi_ccoley
  h100               0/4 free

ou_cheme_gpu
  h200              0/16 free  (3 preemptable, but node planned for a queued job)
  rtx_pro_6000      0/24 free  +10 preempt

mit_normal_gpu
  b200              1/96 free  (16 on drain/down/reserved/planned)
  h100               0/4 free
  h200             0/104 free  (9 on drain/down/reserved/planned)
  l40s             3/212 free  +2 preempt  (2 blocked by CPU/mem)  (7 on drain/down/reserved/planned)

mit_preemptable
  a100             1/273 free  (18 blocked by CPU/mem)  (19 on drain/down/reserved/planned)
  b200              1/96 free  (16 on drain/down/reserved/planned)
  ...
```

- `3/212 free`: GPUs you could use now, out of the total.
- `+N preempt`: extra GPUs available by preempting lower-priority jobs. Not counted as free.
- `blocked by CPU/mem`, or `idle, no cpu` for a single node: idle GPUs without a proportional share of the node's CPUs and memory left.
- `planned`: Slurm is holding the node for a queued job.

Partitions share nodes, so don't add their counts together. To choose which partitions the summary covers, edit `SUMMARY_PARTITIONS` at the top of `fgpu`.

### One GPU type: `fgpu h200`

```
TOTAL: 2/270 free  (9 excluded on drain/down/reserved/maint/etc.)

node2433:  0/8  [MIXED+PLANNED]
node2500:  0/8  [ALLOCATED]
node3000:  0/8  [MIXED+RESERVED]
node4100-c1: 0/8  [IDLE+DRAIN]
node4500:  1/8  [MIXED+COMPLETING]
node4600:  1/8  [MIXED]
...
```

### Queue: `fgpu -q ou_cheme_gpu`

```
h200 / ou_cheme_gpu  16 GPUs

  free now   ███░░░░░░░░░░░░░  3
  in 1h      ████░░░░░░░░░░░░  4
  in 6h      █████████░░░░░░░  9
  in 1d      ███████████████░  15
  in 3d      ████████████████  16

  queue      ████████████████▶  19 wanted by 6 jobs
             user       GPUs   time limit       earliest start
             user1         8   1d               in 5h29m (Wed Dec 23 23:29)
             user2         4   3d               -
             user3         4   7d               in 20h27m (Thu Dec 24 14:26)
             +2 more       3

  new job    ~1d5h (Thu Dec 24 23:29)

rtx_pro_6000 / ou_cheme_gpu  24 GPUs

  free now   ██████████░░░░░░░░░░░░░░  10
  in 1d      ████████████░░░░░░░░░░░░  12
  in 3d      ███████████████████████░  23
  in 7d      ████████████████████████  24

  queue      ██  2 wanted by 2 jobs
             user       GPUs   time limit       earliest start
             user4         2*  6h each          in 6h (Wed Dec 23 23:59)

  new job    now

█ idle  █ preemptable  █ job hits its time limit  ░ still busy
* some jobs accept any GPU type. Earliest start is Slurm's estimate (- if none).
Rough guide: jobs often end early. Details: --full
```

- **Free bars**: green is idle, cyan is preemptable (so "free now" includes both), yellow is GPUs whose jobs will have reached their time limit.
- **`queue`**: GPUs wanted, on the same scale. `▶` means more are wanted than the partition has. Jobs held back by user limits or dependencies are left out; `--full` includes them.
- **`new job`**: roughly when a 1-GPU job submitted now would start, behind everyone waiting. It ignores priority, CPU and memory limits, and future submissions.

## fcpu

```bash
fcpu             # mit_preemptable (the default)
fcpu mit_normal
```

Prints total free CPUs, counts of free, mixed and full nodes, and a breakdown by node size. Drained and down nodes are not excluded, so the free count can be too high.
