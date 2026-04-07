FROM comfyui-nvidia-docker:ubuntu24_cuda13.1-20260121-optimized
RUN pip install --no-cache-dir --break-system-packages demucs diffq torchcodec
WORKDIR /data
ENTRYPOINT ["python3", "-m", "demucs", "--out", "/data/separated"]
