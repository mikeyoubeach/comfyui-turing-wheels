# ComfyUI Turing Wheels

Prebuilt Python wheels for running ComfyUI-INT8-Fast on **Turing architecture GPUs** (RTX 20 series, GTX 16 series, Compute Capability 7.5).

## Contents

### triton-windows v3.7.1 (Turing MMAv2)
Re-enables MMAv2 on Turing GPUs, needed by ComfyUI-INT8-Fast for INT8 quantization acceleration.

### SageAttention2 v2.1.2 (Ph0rk0z fork)
Prebuilt for Windows with CUDA 12.8 + MSVC 14.50, sm_75 support.

## Build Environment

- **OS**: Windows
- **GPU**: RTX 2080 Ti (CC 7.5)
- **CUDA**: 12.8
- **MSVC**: 14.50 (VS 2026)
- **Python**: 3.12
- **PyTorch**: 2.11.0+cu128
