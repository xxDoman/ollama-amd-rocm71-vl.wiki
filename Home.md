Welcome to the ollama-amd-rocm71-vl wiki!

**[GUIDE] Ollama 0.13.5 + ROCm 7.1 on AMD Radeon Instinct MI50 (32GB) – It works! (Docker & Host)**

Hi everyone,

I’d like to share the results of my struggle to run the latest version of Ollama (0.13.5) on an AMD Radeon Instinct MI50 (32GB) using the latest ROCm 7.1 drivers.

Why is this important? Older versions (e.g., 0.12.3) worked stably, but they lacked support for the new Vision-Language (VL) models. On the other hand, newer versions (0.13.x) using the standard binaries would crash the “runner” when trying to detect the GPU on this card.

#### Test setup

- GPU: AMD Radeon Instinct MI50 32GB (gfx906)  
- OS: Ubuntu 24.04.3 LTS (Kernel 6.14.0)  
- Drivers: ROCm 7.1.0  
- Ollama: 0.13.5 (with full Vision support)

#### The battle (what did NOT work)

- Ollama detected the GPU, but the `ollama-runner` process crashed (segmentation fault / runner crashed) during HIP backend initialization.
- Attempts to “transplant” libraries from the old version into the new one failed (ABI incompatibility).

### Solution: build on the host

The key to success was compiling Ollama (and its libraries) directly for the MI50 architecture on the host, and then packaging it into a container.

1. **Host installation:** I used AMDGPU 7.1 drivers (`usecase=rocm,hip`) on Ubuntu 24.04.
2. **Build and tensor libs:** Built Ollama from source, linking against system ROCm 7.1 libraries, and manually added tensor libraries (`rocBLAS`) for the MI50 architecture into the archive.
3. **Environment variables:** Forced MI50 (gfx906) support via `HSA_OVERRIDE_GFX_VERSION=9.0.6`.

### Ready-to-use Docker image

So you don’t have to go through the compilation process, I prepared a ready image.

Docker Hub: `xxdoman/ollama-amd-rocm71-vl`

---
### 0. Host Compatibility & Preparation

Before running Docker, you must ensure that your host system correctly identifies the MI50 card and has the necessary drivers/modules loaded.

#### 1. Check Hardware Visibility

First, verify if the Linux kernel sees the card on the PCI bus:

```bash
lspci -nn | grep -E "1002|Display|3D"

```

You should see an entry for a "Vega 20" or "Radeon Instinct MI50".

#### 2. Install ROCm Drivers on Host (Ubuntu 24.04)

If the card is not detected or `rocminfo` is missing, install the ROCm stack. For **Ubuntu 24.04 (Noble)** and **ROCm 7.1**, use these commands:

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Download and install the AMDGPU repository
wget https://repo.radeon.com/amdgpu-install/7.1/ubuntu/noble/amdgpu-install_6.3.70100-1_all.deb
sudo apt install ./amdgpu-install_6.3.70100-1_all.deb

# Install ROCm and HIP (No-DKMS version if using modern kernel)
sudo amdgpu-install --usecase=rocm,hip --no-dkms

```

#### 3. Test Device Nodes & Permissions

Docker needs access to specific device nodes. Check if they exist:

```bash
ls -l /dev/kfd /dev/dri/render*

```

**Crucial:** Your user must be in the `render` and `video` groups to access the GPU:

```bash
sudo usermod -aG render $USER
sudo usermod -aG video $USER
# Log out and log back in for changes to take effect.

```

#### 4. Final Host Verification

Run these two commands on the host. If they fail, Docker will not work:

* **Check ROCm info:** `rocminfo` (Look for `Name: gfx906`).
* **Check SMI:** `rocm-smi` (Should show your MI50 and current temperatures).

---

## HOW TO RUN (2 methods)

### Option 1: Standalone Ollama (Terminal / API)

If you only need the backend to work in the terminal, use:

```bash
docker run -d \
  --device /dev/kfd \
  --device /dev/dri \
  -e HSA_OVERRIDE_GFX_VERSION=9.0.6 \
  -p 11434:11434 \
  --name ollama-mi50 \
  xxdoman/ollama-amd-rocm71-vl:latest
```

### Option 2: Bundle with Open WebUI

If you want a nice GUI (like ChatGPT), it’s best to connect Ollama and Open WebUI on the same Docker network. Just change the IP to localhost (127.0.0.1) if you’re testing locally.

1. Create a dedicated Docker network:

```bash
docker network create ollama-net
# Check:
docker network ls
```

2. Stop old containers (if you have any):

```bash
docker stop ollama-mi50 open-webui
docker rm ollama-mi50 open-webui
```

3. Run Ollama in that network:  
Note: the container name (`--name ollama`) is key here, because it becomes the hostname.

```bash
docker run -d \
  --name ollama \
  --network ollama-net \
  --device /dev/kfd \
  --device /dev/dri \
  -e HSA_OVERRIDE_GFX_VERSION=9.0.6 \
  -v ollama_models:/root/.ollama \
  -p 11434:11434 \
  xxdoman/ollama-amd-rocm71-vl:latest
```

4. Run Open WebUI on the same network:

```bash
docker run -d \
  --name open-webui \
  --network ollama-net \
  -p 3000:8080 \
  -e OLLAMA_BASE_URL=http://ollama:11434 \
  ghcr.io/open-webui/open-webui:latest
```

Key point: `http://ollama:11434` works because the containers are on the same `ollama-net` network.

5. Open in your browser:  
Go to: `http://localhost:3000`  
Open WebUI will detect Ollama automatically—no need to enter the host IP.

6. Quick test from the host (optional):

```bash
curl http://localhost:11434/api/tags
```

---

## Tests

### 1) Power limited to 160W

Model: `qwen3-vl:8b`

```bash
sudo rocm-smi --setpoweroverdrive 160
```

```
========================= ROCm System Management Interface =========================
============================= Set GPU Power OverDrive ==============================
GPU[0]          : Successfully set power to: 160W
====================================================================================
=============================== End of ROCm SMI Log ================================
```

```bash
for i in 1 2; do
  curl -s http://127.0.0.1:11434/api/generate \
    -H 'Content-Type: application/json' \
    -d '{
      "model":"qwen3-vl:8b",
      "prompt":"Napisz długi tekst po polsku.",
      "stream":false,
      "keep_alive":"10m",
      "options":{
        "num_predict":512,
        "temperature":0.7
      }
    }' \
  | jq '{
      prompt_eval_count,
      prompt_eval_duration,
      prompt_tok_s: (if (.prompt_eval_duration>0) then (.prompt_eval_count / (.prompt_eval_duration/1000000000.0)) else null end),
      eval_count,
      eval_duration,
      gen_tok_s: (if (.eval_duration>0) then (.eval_count / (.eval_duration/1000000000.0)) else null end),
      total_duration,
      load_duration
    }'
done
```

Response:

```bash
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 90103251,
  "prompt_tok_s": 210.86919494170084,
  "eval_count": 512,
  "eval_duration": 8245973268,
  "gen_tok_s": 62.09091193478751,
  "total_duration": 11479758894,
  "load_duration": 2979098769
}
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 16327358,
  "prompt_tok_s": 1163.6910270479768,
  "eval_count": 512,
  "eval_duration": 8262148061,
  "gen_tok_s": 61.969356663650814,
  "total_duration": 8480675842,
  "load_duration": 75909349
}
```

With default power settings:

```bash
sudo rocm-smi --resetpoweroverdrive
```

```
========================= ROCm System Management Interface =========================
============================ Reset GPU Power OverDrive =============================
GPU[0]          : Successfully reset Power OverDrive to: 225W
====================================================================================
=============================== End of ROCm SMI Log ================================
```

```bash
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 89801185,
  "prompt_tok_s": 211.57849977146736,
  "eval_count": 512,
  "eval_duration": 7528056960,
  "gen_tok_s": 68.0122377820053,
  "total_duration": 9974751427,
  "load_duration": 2203166919
}
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 16256884,
  "prompt_tok_s": 1168.7356568454325,
  "eval_count": 512,
  "eval_duration": 7545702814,
  "gen_tok_s": 67.85318910917819,
  "total_duration": 7766400519,
  "load_duration": 75704025
}
```

### 2) Power limited to 160W

Model: `qwen3-vl:32b`

```bash
for i in 1 2; do
  curl -s http://127.0.0.1:11434/api/generate \
    -H 'Content-Type: application/json' \
    -d '{
      "model":"qwen3-vl:32b",
      "prompt":"Napisz długi tekst po polsku.",
      "stream":false,
      "keep_alive":"10m",
      "options":{
        "num_predict":512,
        "temperature":0.7
      }
    }' \
  | jq '{
      prompt_eval_count,
      prompt_eval_duration,
      prompt_tok_s: (if (.prompt_eval_duration>0) then (.prompt_eval_count / (.prompt_eval_duration/1000000000.0)) else null end),
      eval_count,
      eval_duration,
      gen_tok_s: (if (.eval_duration>0) then (.eval_count / (.eval_duration/1000000000.0)) else null end),
      total_duration,
      load_duration
    }'
done
```

```bash
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 283588131,
  "prompt_tok_s": 66.99857265888183,
  "eval_count": 512,
  "eval_duration": 29597223811,
  "gen_tok_s": 17.298919765904255,
  "total_duration": 35085680263,
  "load_duration": 5039494950
}
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 56549141,
  "prompt_tok_s": 335.990956962547,
  "eval_count": 512,
  "eval_duration": 29777912527,
  "gen_tok_s": 17.193952045354532,
  "total_duration": 30047146664,
  "load_duration": 76345965
}
```

At 225W (default):

```bash
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 51184593,
  "prompt_tok_s": 371.2054523907223,
  "eval_count": 512,
  "eval_duration": 26354778379,
  "gen_tok_s": 19.427217054800643,
  "total_duration": 26614239095,
  "load_duration": 74661972
}
{
  "prompt_eval_count": 19,
  "prompt_eval_duration": 51885821,
  "prompt_tok_s": 366.1886741659152,
  "eval_count": 512,
  "eval_duration": 26412711206,
  "gen_tok_s": 19.384605995453143,
  "total_duration": 26667718560,
  "load_duration": 69373248
}
```

### 📊 Performance comparison (generation speed)

```markdown
 📈 Performance summary (tok/s)

**Qwen3-VL 8B**

* 160W: ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 62.1

* 225W: ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 68.0 (+9.5%)

**Qwen3-VL 32B**

* 160W: ▓▓▓▓▓▓ 17.3

* 225W: ▓▓▓▓▓▓▓ 19.4 (+12.1%)

> **Conclusions from the tests:**
> The MI50 shows great power efficiency at 160W.
> Reducing the power limit by **30%** (from 225W to 160W) results in only about a **~10%** performance drop,
> which significantly improves thermals (and overall “noise/comfort”) with minimal speed loss.
```


❄️ Cooling & Stability: MI50 is passive. I'm using an AliExpress fan shroud + turbo blower controlled via CoolerControl. Crucial: Set your fan curve based on GPU Temp Junction.

Full Load (225W): Junction stays at ~86°C (safe). GPU in sys monitor at ~65°C (~70°C max)
 
## Important notes

- Passing through `/dev/kfd` and `/dev/dri` is required.
- `HSA_OVERRIDE_GFX_VERSION=9.0.6` is essential—without it the runner won’t start properly.
- If you have memory issues or “runner crashed” when loading models, it’s worth trying `HSA_ENABLE_SDMA=0` (it works for me without it, but on some setups it helps).

---







Good luck testing VL models on “retired” MI50s! Let me know how it runs for you.