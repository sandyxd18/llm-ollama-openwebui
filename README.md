# Run LLM on Ollama and OpenWebUI
This setup was tested on Ubuntu 24.04 using an NVIDIA GPU.

## Install NVIDIA Driver

a. Check your GPU:
```bash
sudo lspci | grep -i nvidia
```

b. List available driver versions:
```bash
sudo ubuntu-drivers list
```

Example output:
```bash
nvidia-driver-590-open
nvidia-driver-580-open
nvidia-driver-570-open
nvidia-driver-535
nvidia-driver-590
nvidia-driver-580
nvidia-driver-570
nvidia-driver-535-server
nvidia-driver-590-server-open
nvidia-driver-580-server-open
nvidia-driver-570-server-open
nvidia-driver-535-open
nvidia-driver-590-server
nvidia-driver-580-server
nvidia-driver-570-server
nvidia-driver-535-server-open
```

c. Choose a driver version and install it (example: `nvidia-driver-580-open`):
```bash
sudo ubuntu-drivers install nvidia:580-open
sudo apt update && sudo apt install -y nvidia-utils-580
```

d. Reboot:
```bash
sudo reboot
```

e. Verify the driver:
```bash
nvidia-smi
```

## Install NVIDIA CUDA

a. Install prerequisites:
```bash
sudo apt update && sudo apt install -y --no-install-recommends curl gnupg2 wget
```

b. Install the `cuda-keyring` package:
```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
```

c. Install CUDA Toolkit:
```bash
sudo apt update && sudo apt install -y cuda-toolkit nvidia-gds
```

d. Reboot:
```bash
sudo reboot
```

## Install Docker

a. Configure Docker’s `apt` repository:
```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

b. Install Docker packages:
```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

c. Enable Docker service:
```bash
sudo systemctl enable --now docker
```

d. Create the `docker` group (if it doesn’t exist):
```bash
sudo groupadd docker || true
```

e. Add your user to the `docker` group:
```bash
sudo usermod -aG docker $USER
```

Log out and log back in for the group change to take effect.

## Install NVIDIA Container Toolkit

a. Configure the repository:
```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
    sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

b. Install NVIDIA Container Toolkit packages:
```bash
sudo apt update && sudo apt install -y \
    nvidia-container-toolkit nvidia-container-toolkit-base \
    libnvidia-container-tools libnvidia-container1
```

c. Restart Docker:
```bash
sudo systemctl restart docker
```

## Run the Application

a. Clone this repository:
```bash
git clone https://github.com/sandyxd18/llm-ollama-openwebui.git
cd llm-ollama-openwebui/
```

b. Start the application with Docker Compose:
```bash
docker compose up -d
```

## Add LLM Models

a. Pull your preferred models for Ollama (examples):
```bash
docker exec -it ollama ollama pull qwen2.5:3b
docker exec -it ollama ollama pull deepseek-r1:7b
```

b. Run a model:
```bash
docker exec -it ollama ollama run qwen2.5:3b
```

## Update & Maintenance

a. Update container images:
```bash
docker compose pull
docker compose up -d
```

b. Check container logs:
```bash
docker logs -f ollama
docker logs -f openwebui
```