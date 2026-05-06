# 2PC Experiment Bundle

This repository keeps the code used for the current BERT, GPT-2, and LLaMA2
secure inference experiments. Model weights, caches, and runtime results are not included.

## Main Directories

- `bert_gpt_experiment/`
  used for the BERT and GPT-2 paths.

- `llama_experiment/`
  used for the LLaMA2 path.

- `offline_experiment/`
  CPU offline PCG baseline tree.

- `llama_training_scripts/`
  Extra LLaMA-related training / helper code.

## Environment

Install at least:

- CUDA toolkit with `nvcc`
- NVIDIA driver
- OpenMPI with `mpirun` and `mpicxx`
- Python
- CUDA-enabled PyTorch
- Python packages from `requirements.polytransformer.txt`
- Extra Python packages required by SHAFT/CrypTen

For the offline CPU path, you additionally need:

- OpenMP-capable C++ toolchain with C++20 support
- `libsodium`, `boost`, `openssl`
- `libOTe`, `cryptoTools`, and `coproto`
- headers such as
  `libOTe/TwoChooseOne/Iknp/IknpOtExtSender.h`

## Manual Entry Points

Build BriLLMFlow online binary:

- `brillmflow_2pc/BMT/gpu_matrix_beaver_online.cu`
- output binary name: `build/gpu_matrix_beaver`
- choose CUDA arch / MPI / compiler flags for the target machine

BERT command:

- `bert_gpt_experiment/examples/text-classification/run_glue_private.py`
- set model / task / sequence length / cost-reporting parameters manually

GPT-2 command:

- `bert_gpt_experiment/examples/text-generation/run_generation_private.py`
- set model / prompt length / generation length / cost-reporting parameters manually

LLaMA2 command:

- `llama_experiment/examples/text-generation/run_generation_private.py`
- set model / prompt length / generation length / cost-reporting parameters manually

BriLLMFlow online command:

- `build/gpu_matrix_beaver`
- set PCG prefix, iterations, MPI transport, and GPU mapping manually

Offline CPU build:

- `offline_experiment/Makefile`
- build target: `offline`

Offline CPU run:

- `offline_experiment/build/pcg_matrix_beaver`
- set `hostfile`, `OMP_NUM_THREADS`, MPI binding, matrix shape, channels, and
  batch manually

## Notes

- `results/` is runtime-generated.
- `hostfile` is needed.
