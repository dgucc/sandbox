#  HOW TO INSTALL llama.cpp ON LINUX FOR LOCAL AI (INFERENCE)

[linuxtricks - llama.cpp](https://www.linuxtricks.fr/wiki/ia-installer-llama-cpp-pour-servir-des-llm-nvidia-amd-cpu)

## Installer les outils de developpement et les dépendances

- Check NVIDIA et pile CUDA 

`$ nvidia-smi`

```bash
$ sudo apt install git cmake build-essential libssl-dev spirv-headers
$ sudo apt install cuda-toolkit cuda-nvcc-13
```

<details>
<summary>
E: Unable to locate package cuda-toolkit | cuda-nvcc-13
</summary>
<pre>
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-ubuntu2404.pin
sudo mv cuda-ubuntu2404.pin /etc/apt/preferences.d/cuda-repository-pin-600
wget https://developer.download.nvidia.com/compute/cuda/13.5.1/local_installers/cuda-repo-ubuntu2404-13-5-local_13.5.1-1_amd64.deb
sudo dpkg -i cuda-repo-ubuntu2404-13-5-local_13.5.1-1_amd64.deb
sudo cp /var/cuda-repo-ubuntu2404-13-5-local/cuda-*-keyring.gpg /usr/share/keyrings/
sudo apt-get update
sudo apt-get -y install cuda-toolkit-13-5
</pre>
</details>



## Récupération de sources et compilation

```bash
# On récupère les sources :
git clone https://github.com/ggml-org/llama.cpp

# On se rend dans le dossier :
cd llama.cpp

# Et on prépare à la compilation.
# Cas carte NVidia :
cmake -B build -DGGML_CUDA=ON  -DCMAKE_CUDA_COMPILER=/usr/local/cuda-13.5/bin/nvcc

# Si GCC est trop récent, on pourra outrepasser les vérifs en ajoutant -DCMAKE_CUDA_FLAGS="-allow-unsupported-compiler"

# Si vous n'avez pas de GPU vous pouvez utiliser le CPU, ça ne sera pas très performant mais vous pourrez quand même manipuler :
# cmake -B build

# Et on compile (le nproc c'est pour compiler avec tous les CPU dispo sur la machine) :
cmake --build build --config Release -j $(nproc)
```

## Installation de llamacpp

```bash
# On va installer les fichiers compilés :
sudo mv build/bin/* /opt/llamacpp/bin/

# On va ajouter dans le PATH le chemin de llamacpp :
echo "export PATH=$PATH:/opt/llamacpp/bin" >> ~/.bashrc

# Pour aller chercher les bibliothèques partagées dans le bon dossier, on ajoute ceci dans notre .bashrc :
echo "export LD_LIBRARY_PATH=/opt/llamacpp/bin" >> ~/.bashrc

# Les modèles sont stockés par défaut dans /home/llamacpp/.cache/llama.cpp/.
# Si on veut les stocker ailleurs comme dans le dossier models précédemment créé, on pourra exporter 2 variables en plus :
echo "export LLAMA_CACHE=/media/extradisk/llamacpp/models"  >> ~/.bashrc
echo "export HF_HUB_CACHE=/media/extradisk/llamacpp/models"  >> ~/.bashrc

# On recharge l'environnement bash :
source ~/.bashrc

```

## Créer un User dédié

```bash
# as root
sudo -i

# créer un utilisateur dédié pour llamacpp :
useradd -m llamacpp

# Ajouter l'utilisateur au groupe render :
gpasswd -a llamacpp render

# On va ajouter dans le PATH le chemin de llamacpp :
echo "export PATH=$PATH:/opt/llamacpp/bin" >> /home/llamacpp/.bashrc

# Pour aller chercher les bibliothèques partagées dans le bon dossier, on ajoute ceci dans notre .bashrc :
echo "export LD_LIBRARY_PATH=/opt/llamacpp/bin" >> /home/llamacpp/.bashrc

# Les modèles sont stockés par défaut dans /home/llamacpp/.cache/llama.cpp/.
# Si on veut les stocker ailleurs comme dans le dossier models précédemment créé, on pourra exporter 2 variables en plus :
echo "export LLAMA_CACHE=/opt/llamacpp/models/"  >> /home/llamacpp/.bashrc
echo "export HF_HUB_CACHE=/opt/llamacpp/models/"  >> /home/llamacpp/.bashrc

# On prévoit de suite le répertoire de travail de llamacpp :
mkdir -p /opt/llamacpp/bin
chown -R llamacpp /opt/llamacpp

usermod -a -G llamacpp $USER

```

## Lancer un serveur llamacpp

```bash
# Une fois que tout est bon, on va lancer le serveur llamacpp, et je prends le modèle unsloth/gemma-4-12b-it-GGUF:Q4_K_M dans ce tuto.

# Si vous voulez un modèle relativement léger et qui peut tenir dans 3Gb de VRAM, prenez unsloth/Qwen3.5-4B-GGUF:Q4_K_M. 
# J'aime bien les modèles de chez Unsloth, modifiés et tunés, au format GGUF évidemment : https://huggingface.co/unsloth Adaptez avec le modèle que vous voulez.
llama-server -hf unsloth/gemma-4-12b-it-GGUF:Q4_K_M \
   --ctx-size 16384 \
   --temp 1.0 \
   --top-p 0.95 \
   --top-k 20 \
   --min-p 0.00 \
   --host 0.0.0.0 \
   --port 8080


A propos des options :

>  -hf unsloth/gemma-4-12b-it-GGUF:Q4_K_M : On charge le modèle depuis Hugging Face  
>  `--ctx-size 16384` : Fenêtre de contexte de 32k tokens  
>  `--temp 1.0` : Température de 1 (pas trop créatif)  
>  `--top-p 0.95` : Nucleus Sampling. Le modèle ne choisit que parmi les mots dont la probabilité cumulée atteint 95%.  
>  `--top-k 20` : Limite le choix aux 20 mots les plus probables uniquement. (meilleure cohérence)  
>  `--host 0.0.0.0` : Le serveur web écoute sur toutes les interfaces réseau  
>  `--port 8000` : Port d'écoute du serveur API  
> Si on veut, pour les modèles ayant le mode raisonnement le désactiver, je vous propose 3 options à ajouter (comme çà, ça fonctionne sur Qwen et Gemma) :  
>  `--reasoning off --reasoning-budget 0`  


```bash
# Le premier lancement téléchargera le modèle depuis Hugging Face, ce qui peut prendre du temps selon la connexion internet et la taille du modèle !

# Si on a déjà les modèles en GGUF, on pourra en lieu et place de l'option -hf utiliser l'option -m avec le chemin du modèle.

# Une fois démarré :
Downloading mmproj-BF16.gguf ─────────────────────────────────────── 100%
Downloading gemma-4-12b-it-Q4_K_M.gguf ───────────────────────────── 100%
3.21.916.602 I srv    load_model: loading model 'unsloth/gemma-4-12b-it-GGUF:Q4_K_M'
3.24.758.466 I srv    load_model: loaded multimodal model, '/opt/llamacpp/models/models--unsloth--gemma-4-12b-it-GGUF/snapshots/fc034cfff751157913579611efad8462ac1be606/mmproj-BF16.gguf'
3.24.769.972 I srv    load_model: initializing, n_slots = 4, n_ctx_slot = 16384, kv_unified = 'true'
3.24.777.681 I srv  llama_server: model loaded
3.24.777.694 I srv  llama_server: listening on http://0.0.0.0:8080

# Si on utilise un pare-feu, on ouvrira le port 8080 :
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --reload

```


## Tester le modèle

Script python chatbot  
Je vous propose un petit script python pour tester ce modèle en mode chatbot sur mon github : https://github.com/aaaaadrien/miscripts/tree/main/ia/chat-llm  


<details>
<summary>chat-llm (python)</summary>

```python
#!/usr/bin/env python3

import requests
import json
import sys
import time
import configparser
import os

# ==============================
# CHARGEMENT CONFIGURATION
# ==============================

CONFIG_FILE = 'chat-llm.conf'

# Vérification de la présence du fichier
if not os.path.exists(CONFIG_FILE):
    print(f"Erreur : Le fichier '{CONFIG_FILE}' est introuvable.")
    print("Veuillez le créer avec la section [DEFAULT] appropriée.")
    sys.exit(1)

config = configparser.ConfigParser()
config.read(CONFIG_FILE)

try:
    settings = config['DEFAULT']
    
    API_BASE = settings.get('API_BASE')
    MODEL_NAME = settings.get('MODEL_NAME')
    SYSTEM_PROMPT = settings.get('SYSTEM_PROMPT', "Tu es un assistant utile, clair et concis.")
    MAX_HISTORY = int(settings.get('MAX_HISTORY', 10))

except KeyError as e:
    print(f"Erreur de configuration : Clé manquante {e}")
    sys.exit(1)
except ValueError:
    print("Erreur : MAX_HISTORY doit être un nombre entier.")
    sys.exit(1)

# ==============================
# CHAT LOOP
# ==============================

def chat():
    print(f"Chat CLI - {MODEL_NAME}")
    print(f"Endpoint : {API_BASE}")
    print("Tape '/bye' pour quitter ou 'clear' pour réinitialiser.\n")

    system_prompt = {"role": "system", "content": SYSTEM_PROMPT}
    messages = [system_prompt]

    while True:
        try:
            user_input = input("> ").strip()
            
            if not user_input: continue
            if user_input.lower() in ("exit", "quit", "/bye"):
                print("Bye")
                break
            if user_input.lower() == "clear":
                messages = [system_prompt]
                print("Historique effacé.\n")
                continue

            messages.append({"role": "user", "content": user_input})

            payload = {
                "model": MODEL_NAME,
                "messages": messages,
                "temperature": 0.7,
                "max_tokens": 1024,
                "stream": True 
            }

            start_time = time.perf_counter()
            first_token_time = None

            response = requests.post(
                f"{API_BASE}/chat/completions",
                headers={"Content-Type": "application/json"},
                json=payload,
                stream=True,
                timeout=300
            )
            response.raise_for_status()

            print("\n>> ", end="", flush=True)
            full_assistant_msg = ""

            for line in response.iter_lines():
                if line:
                    decoded_line = line.decode('utf-8').strip()
                    if not decoded_line.startswith('data: '):
                        continue
                        
                    line_data = decoded_line.removeprefix('data: ').strip()
                    
                    if line_data == '[DONE]': 
                        break
                    
                    try:
                        chunk = json.loads(line_data)
                        # llama-server renvoie parfois des chunks sans la clé "content"
                        delta = chunk.get('choices', [{}])[0].get('delta', {})
                        content = delta.get('content', '')
                        
                        if content:
                            if first_token_time is None:
                                first_token_time = time.perf_counter()
                            
                            print(content, end="", flush=True)
                            full_assistant_msg += content
                            
                    except json.JSONDecodeError:
                        continue

            end_time = time.perf_counter()
            total_duration = end_time - start_time
            ttft = (first_token_time - start_time) if first_token_time else 0

            print(f"\n\nTemps total : {total_duration:.2f}s | TTFT : {ttft:.2f}s")
            print("-" * 40 + "\n")

            messages.append({"role": "assistant", "content": full_assistant_msg})

            # Gestion de la limite d'historique (système + x derniers messages)
            if len(messages) > MAX_HISTORY:
                messages = [system_prompt] + messages[-(MAX_HISTORY-1):]

        except KeyboardInterrupt:
            print("\nBye")
            sys.exit(0)
        except requests.exceptions.ConnectionError:
            print(f"\nErreur : Impossible de se connecter à {API_BASE}")
        except Exception as e:
            print(f"\nErreur : {e}")

if __name__ == "__main__":
    chat()
```
</details>

chat-llm.conf :   
```ini
[DEFAULT]
# API a utiliser (2 exemples en dessous)
# API_BASE = http://localhost:11434/v1    # Ollama
# API_BASE = http://localhost:8000/v1     # vLLM
API_BASE = http://192.168.21.144:11434/v1

# Le nom du modèle.
# Note : avec vLLM ou llama-server, ce paramètre est ignoré côté serveur 
# car il sert le modèle préchargé, mais il est requis dans le payload.
#MODEL_NAME = gemma3:4b # Exemple Ollama
#MODEL_NAME = openai/gpt-oss-20b # Exemple VLLM
MODEL_NAME = gemma3:4b

SYSTEM_PROMPT = Tu es un assistant utile, clair et concis.

MAX_HISTORY = 10
```



## Créer un service systemd
```bash
# Pour cette partie, on revient en root.
sudo -i
# Pour que llamacpp démarre automatiquement au boot, on va créer un service systemd :
vim /etc/systemd/system/llamacpp.service
```

Voici le contenu du service (adaptez avec le modèle et les options à utiliser) :
```ini
[Unit]
Description=Llamacpp Server
After=network.target
[Service]
User=llamacpp
WorkingDirectory=/opt/llamacpp/bin/
Environment=LD_LIBRARY_PATH=/opt/llamacpp/bin
Environment=LLAMA_CACHE=/opt/llamacpp/models/
Environment=HF_HUB_CACHE=/opt/llamacpp/models/
ExecStart=/opt/llamacpp/bin/llama-server -hf unsloth/gemma-4-12b-it-GGUF:Q4_K_M --ctx-size 256000 --temp 0.4 --top-p 0.95 --top-k 20 --min-p 0.00 --host 0.0.0.0 --port 8080
Restart=always
RestartSec=10
[Install]
WantedBy=multi-user.target
```

```bash
# On recharge systemd :
systemctl daemon-reload

# On active et démarre le service :
systemctl enable --now llamacpp
```


Et voilà, on peut utiliser notre modèle via Llamacpp.
Contrairement à Ollama, ici, seul 1 modèle est mis à disposition. 
---

Augmenter la VRAM à 42GB : `ttm.pages_limit=4194304 ttm.page_pool_size=4194304 amd_iommu-off` 
```bash
sudo -i
cat /proc/cmdline 
BOOT_IMAGE-(hd0,gpt2)/vmlinuz-7.3.6-300.fc45.x86_64 root-/dev/mapper/rootvg-rootlv ro rd.lvm.lv-rootvg/rootlv rhgb quiet ttm.pages_limit=4194304 ttm.page_pool_size=4194304 amd_iommu-off 
```
