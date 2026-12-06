# Ollama

[cf. linuxtricks.fr : IA : Installer un Modèle de Langage (LLM) avec Ollama](https://www.linuxtricks.fr/wiki/print.php?id=1052)  
[setup mistakes](https://localaimaster.com/blog/ollama-setup-mistakes)  

 * [Memo](#memo)
 * [Get Computer Specs](#get-computer-specs)
 * [Install ollama](#install-ollama)
 * [Customize ollama config](#customize-ollama-config)
 * [OpenCode Ollama context window](#opencode-ollama-context-window)
 * [Customize models](#customize-models)
 * [Load models from other disk](#load-models-from-other-disk)
 * [How to update all models](#how-to-update-all-models)
 * [How to update Ollama](#how-to-update-Ollama)
 * [Sort ollama list ](#sort-ollama-list)
 * [Translate text through ssh](#translate-text-through-ssh)
 * [Claude Code with Ollama](#claude-code-with-ollama)
 * [Ollama - RAG with Page Assist](#ollama-rag-with-page-assist)

## Memo

### Get Computer Specs

```powershell
$os = Get-CimInstance Win32_OperatingSystem;
$cs = Get-CimInstance Win32_ComputerSystem;
$cpu = Get-CimInstance Win32_Processor;
$gpus = @(Get-CimInstance Win32_VideoController);
$disks = @(Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'");
[pscustomobject]@{Computer=$cs.Name;
RAM_GB=[math]::Round($cs.TotalPhysicalMemory/1GB,1);
CPU=$cpu.Name;
Cores=$cpu.NumberOfCores;
Threads=$cpu.NumberOfLogicalProcessors;
GPU=($gpus | ForEach-Object { "$($_.Name) / VRAM=$([math]::Round($_.AdapterRAM/1GB,1))GB" }) -join ';';
DiskFree_GB=[math]::Round($disks.FreeSpace/1GB,1);
OS=$os.Caption } | Format-List
```


```bash
#!/usr/bin/env bash

computer=$(hostname)
ram_gb=$(free -b | awk '/^Mem:/ {printf "%.1f", $2 / 1024 / 1024 / 1024}')
cpu=$(lscpu | awk -F: '/Model name/ {
    sub(/^[[:space:]]+/, "", $2)
    print $2
    exit
}')
cores=$(lscpu -p=Core,Socket | awk '!/^#/ {print}' | sort -u | wc -l)
threads=$(nproc --all)

gpus=$(lspci 2>/dev/null |
    awk -F': ' '/VGA compatible controller|3D controller|Display controller/ {
        print $2 " / VRAM=N/A"
    }' |
    paste -sd '; ' -)

disk_free_gb=$(df -B1 / | awk 'NR==2 {printf "%.1f", $4 / 1024 / 1024 / 1024}')
os=$(awk -F= '$1 == "PRETTY_NAME" {
    gsub(/"/, "", $2)
    print $2
}' /etc/os-release)

printf 'Computer    : %s\n' "$computer"
printf 'RAM_GB      : %s\n' "$ram_gb"
printf 'CPU         : %s\n' "$cpu"
printf 'Cores       : %s\n' "$cores"
printf 'Threads     : %s\n' "$threads"
printf 'GPU         : %s\n' "${gpus:-N/A}"
printf 'DiskFree_GB : %s\n' "$disk_free_gb"
printf 'OS          : %s\n' "$os"
```



### Install ollama

#### Standard installation
By executing the installation script  
```bash
curl -fsSL https://ollama.com/install.sh | sh`  
>>> Installing ollama to /usr/local
>>> Downloading ollama-linux-amd64.tar.zst
>>> Creating ollama user...
>>> Adding ollama user to render group...
>>> Adding ollama user to video group...
>>> Adding current user to ollama group...
>>> Creating ollama systemd service...
>>> Enabling a(nd starting ollama service...
Created symlink /etc/systemd/system/default.target.wants/ollama.service → /etc/systemd/system/ollama.service.
>>> NVIDIA GPU installed.
```

Or 

#### Manual installation 

<details>
   <summary>step by step</summary>
   
```bash
su -

# Download
wget https://ollama.com/download/ollama-linux-amd64.tgz
# Install
tar -C /usr -xvzf ollama-linux-*.tgz

# Additional for AMD :
wget https://ollama.com/download/ollama-linux-amd64-rocm.tgz
tar -C /usr -xvzf ollama-linux-amd64-rocm.tgz

# Create ollama user
useradd -r -s /bin/false -U -m -d /usr/share/ollama ollama
# Add dgucc to ollama group
usermod -a -G ollama dgucc

# Create systemd service
`$ sudo nano /etc/systemd/system/ollama.service` 
```
</details>


### Customize ollama config

/etc/systemd/system/ollama.service  : 
```ini
[Unit]
Description=Ollama Service
After=network-online.target

[Service]
ExecStart=/usr/bin/ollama serve
User=ollama
Group=ollama
Restart=always
RestartSec=3
Environment="PATH=$PATH"
Environment="OLLAMA_MODELS=/home/ollama/models"
Environment="OLLAMA_HOST=0.0.0.0:11434"

[Install]
WantedBy=default.target
```

### OpenCode Ollama context window

[OpenCode/Ollama context window requires manual configuration](https://github.com/hugo-lorenzo-mato/quorum-ai/issues/257)  

> OpenCode API limitation: Uses @ai-sdk/openai-compatible which doesn't support Ollama-specific options.num_ctx  

```bash
# Linux (systemd)
sudo systemctl stop ollama
sudo nano /etc/systemd/system/ollama.service

# Add:
[Service]
Environment="OLLAMA_CONTEXT_LENGTH=32768"

# Apply:
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

### Customize models

Example : customization of qwen2.5-coder:1.5b  

```bash
mkdir ~/.ollama/custom/qwen
cd ~/.ollama/custom/qwen
```

- create Modelfile
```bash
cat > Modelfile << EOF
FROM qwen2.5-coder:1.5b
# System prompt - define the model's role
SYSTEM """You are a senior software engineer. 
## General 
Always give a response in French but use technical words in English.
You write clean, well-documented code.
You explain your reasoning before writing code.
You always include error handling."""

# Parameters
PARAMETER temperature 0.5
PARAMETER num_ctx 8192
PARAMETER num_predict 1024
PARAMETER top_p 0.9
PARAMETER repeat_penalty 1.1
EOF
```
- Build the custom model  
`ollama create qwen-custom -f Modelfile`  

- Run it
`ollama run qwen-custom`  


### Load models from other disk
```bash
# Mount extradisk with ollama models
sudo mkdir /media/extradisk
sudo chown $USER:$USER /media/extradisk
sudo lsblk -f
sudo nano /etc/fstab
   # extradisk
   UUID=abcc350dd-871f-44a1-aa24-f7dc4685a123 /media/extradisk  ext4  defaults,nofail   0  0
sudo mount -a

sudo nano /etc/systemd/system/ollama.service
   Environment="OLLAMA_MODELS=/media/extradisk/ollama/models"
```
Reload ollama :  

```bash
sudo -i 
# Reload systemd
systemctl daemon-reload
# Activate ollama service
systemctl enable --now ollama
# Check log
journalctl -u ollama
```

### How to update all models
`$ for model in $(ollama list | tail -n +2 | cut -d' ' -f1) ; do echo "*** $model ***" && ollama pull $model && echo "" ; done`  

### How to update Ollama
Backup /etc/systemd/system/ollama.service  
Re-run the installation script  
`curl -fsSL https://ollama.com/install.sh | sh`  

Or 

Manually   
```bash
# Update ollama
ollama -v
# Download last version
wget https://ollama.com/download/ollama-linux-amd64.tgz
# Stop ollama service
systemctl stop ollama.service
# Update restart ollama
tar -C /usr -xvzf ollama-linux-*.tgz
# Start ollama
systemctl start ollama.service
```

### Sort ollama list 
> -k4,4r : sorting on 4th column in reverse order  
> -k3,3n : sorting on 3th column as number  

Example : order by SIZE 
```
ollama list | (head -n 1 && tail -n +2 | sort -k4,4r -k3,3n)
NAME                        ID              SIZE      MODIFIED    
nomic-embed-text:latest     0a109f422b47    274 MB    6 weeks ago    
mxbai-embed-large:latest    468836162de7    669 MB    6 weeks ago    
moondream:latest            55fc3abd3867    1.7 GB    3 weeks ago    
llama3.2:latest             a80c4f17acd5    2.0 GB    6 weeks ago    
granite3.2-vision:latest    3be41a661804    2.4 GB    3 weeks ago    
gemma3:latest               a2af6cc3eb7f    3.3 GB    6 weeks ago    
mistral:latest              6577803aa9a0    4.4 GB    6 weeks ago    
qwen2.5-coder:latest        dae161e27b0e    4.7 GB    6 weeks ago    
deepseek-r1:latest          6995872bfe4c    5.2 GB    3 weeks ago    
minicpm-v:latest            c92bfad01205    5.5 GB    3 weeks ago    
ministral-3:latest          77300ee7514e    6.0 GB    6 weeks ago    
llama3.2-vision:11b         6f2f9757ae97    7.8 GB    3 weeks ago    
```

### Translate text through ssh
```bash
ssh user@192.168.0.69 << EOF
ollama run llama3.2  """traduis en anglais ce qui suit :
Il y a quelque chose de pourri au Royaume du Danemark
"""
EOF
```

### Claude Code with Ollama

1. Update Ollama (Ollama v0.14.0 or later): 
  
backup /etc/systemd/system/ollama.service !  
`$ curl -fsSL https://ollama.com/install.sh | sh`  

2. Install Claude Code:
`$ curl -fsSL https://claude.ai/install.sh | bash`

3. Set environement variables in .bashrc: 
  
> export ANTHROPIC_AUTH_TOKEN=ollama  
> export ANTHROPIC_BASE_URL=http://localhost:11434  
> export ANTHROPIC_API_KEY=""  

4. Launch Claude from Ollama  

`$ ollama launch claude --model qwen2.5:3b`

Choose Models with Tools support  


---

## openwebui with podman  

`$ sudo apt-get install podman`  

`$ sudo nano /etc/systemd/system/openwebui.service`  

```
[Unit]
Description=Open WebUI
After=network.target
[Service]
Restart=always
RestartSec=10
ExecStart=/usr/bin/podman start openwebui
ExecStop=/usr/bin/podman stop openwebui
Environment=PODMAN_SYSTEMD_UNIT=%n

Type=forking
[Install]
WantedBy=multi-user.target
```

`$ sudo systemctl daemon-reload`  
`$ sudo systemctl enable openwebui.service`  

`$ podman run -d --rm -p 3000:8080 -v openwebui:/app/backend/data --name openwebui ghcr.io/open-webui/open-webui:main`  
`$ podman ps`  

Open WebUI in browser : http://localhost:3000/  

`$ podman stop openwebui`  

---

[Chat with a PDF file using Ollama and Langchain](https://m1lt0n.github.io/python/llm/pdf/ollama-ask-a-pdf-file/)

---
[Ollama - RAG with Page Assist](https://www.youtube.com/watch?v=OOa_uaKfMeM)
