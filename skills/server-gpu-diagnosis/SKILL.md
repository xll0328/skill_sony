---
name: server-gpu-diagnosis
description: >-
  Use when diagnosing CUDA, GPU visibility, PyTorch device errors, conda environments, slow jobs, memory pressure, nvidia-smi mismatches, missing /dev/nvidia nodes, or server execution issues; triggers include GPU, CUDA, 显卡, torch.cuda, nvidia-smi, OOM, conda, environment, and 跑不起来.
---

# Server GPU Diagnosis

Use this skill to separate host-level GPU availability from the current process namespace, environment, and framework configuration.

## Diagnosis Ladder

1. Current process:

```bash
pwd
which python
python -V
python - <<'PY'
import os, sys
print("executable", sys.executable)
print("CUDA_VISIBLE_DEVICES", os.environ.get("CUDA_VISIBLE_DEVICES"))
try:
    import torch
    print("torch", torch.__version__)
    print("cuda_available", torch.cuda.is_available())
    print("cuda_count", torch.cuda.device_count())
    if torch.cuda.is_available():
        print("device0", torch.cuda.get_device_name(0))
except Exception as e:
    print("torch_error", repr(e))
PY
```

2. Device namespace:

```bash
ls -l /dev/nvidia* 2>/dev/null || true
nvidia-smi
```

3. Environment:

```bash
conda info --envs 2>/dev/null || true
pip show torch torchvision torchaudio 2>/dev/null || true
```

4. Project scripts:
   - Run any existing preflight or diagnostic script before inventing a new one.
   - Check whether the project pins CUDA, PyTorch, transformers, flash-attn, xformers, or bitsandbytes.

## Common Conclusions

- `nvidia-smi` works but `torch.cuda.is_available()` is false: Python package or CUDA runtime mismatch.
- `/dev/nvidia*` absent: current process/container/sandbox cannot see GPU devices.
- only some GPUs visible: `CUDA_VISIBLE_DEVICES` or scheduler pinning.
- OOM before model load completes: checkpoint size, dtype, batch size, context length, fragmentation, or another process.

## Response Standard

Give:

- the failing layer: device namespace, driver, Python env, framework, or project code
- exact evidence
- smallest next command to confirm or fix

Do not claim a GPU run is valid until the active Python process sees CUDA.
