

### ## 0. Host Compatibility & Preparation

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



