# 01 — Hardware and Design Decisions

## Hardware
- Dell G3 3579 gaming laptop
- 8th-generation Intel Core i7
- NVIDIA GeForce GTX 1050 Ti with 4096 MiB VRAM
- 32 GB DDR4 RAM
- Ubuntu Linux
- OS SSD plus secondary storage mounted at `/mnt/storage`
- Gigabit Ethernet connection

## GPU Verification
```bash
nvidia-smi
```
Observed driver/CUDA reporting during the build:
- NVIDIA driver: `580.159.03`
- CUDA reported by `nvidia-smi`: `13.0`
- Idle VRAM observed near 101 MiB before loading the model

## Storage Verification
```bash
lsblk -f
```
The secondary ext4 volume was mounted at:
```text
/mnt/storage
```
It was selected for model storage to preserve space on the smaller OS SSD.

## Design Choice
The GTX 1050 Ti's 4 GB VRAM was the main constraint. A 4B model with Q4_K_M quantization was selected to preserve useful model quality while allowing most layers to remain GPU accelerated and leaving some VRAM for the desktop/browser.
