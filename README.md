# Ethereum Home Node Deployment (Geth + Lighthouse)

## 1. Project Overview
Déploiement d'un nœud Ethereum complet (**Execution Layer + Consensus Layer**) synchronisé sur le mainnet depuis un VPS Linux, avec compilation des deux clients directement depuis leurs sources, persistance du stockage sur un volume dédié et gestion par `systemd`.

---

## 2. Client Selection
* **Execution Client — Geth (`go-ethereum`) :** choisi pour sa robustesse, son adoption majoritaire sur le réseau et sa compatibilité éprouvée avec l'outillage Ethereum.
* **Consensus Client — Lighthouse :** choisi pour ses performances en Rust, son empreinte mémoire maîtrisée et le support du `--checkpoint-sync-url` permettant une synchronisation rapide du Beacon Node.

---

## 3. System Requirements & Storage Configuration
* **Contrainte matérielle rencontrée :** le VPS fourni ne disposait que d'un disque additionnel de 1 To (`/dev/sdb`), inférieur aux 2 To recommandés pour un nœud complet non élagué.
* **Solution mise en place :**
  1. Formatage du volume additionnel en `ext4` (`mkfs.ext4 /dev/sdb`).
  2. Montage sur `/data` pour héberger les dépôts sources, les binaires compilés et les bases de données (Geth + Lighthouse).
  3. Ajout de l'UUID du disque dans `/etc/fstab` afin de garantir le remontage automatique à chaque redémarrage du VPS.

---

## 4. Step-by-Step Installation Guide

### 4.1 Prérequis système et génération du secret JWT
Installation des outils de compilation et génération du jeton partagé `jwt.hex` utilisé pour authentifier l'Engine API entre Geth et Lighthouse :

```bash
sudo apt update && sudo apt install -y build-essential git curl cmake pkg-config libssl-dev clang protobuf-compiler
sudo mkdir -p /data/geth /data/lighthouse /data/src
openssl rand -hex 32 | tr -d "\n" | sudo tee /data/jwt.hex > /dev/null
sudo chmod 600 /data/jwt.hex
```

### 4.2 Installation de Go et compilation de Geth
Installation de la toolchain Go, puis clonage et compilation de `go-ethereum` depuis les sources dans `/data/src` :

```bash
# Installation de Go (archive officielle dans /usr/local/go et ajout au PATH)
export PATH=$PATH:/usr/local/go/bin
go version

# Compilation de Geth
cd /data/src
git clone [https://github.com/ethereum/go-ethereum.git](https://github.com/ethereum/go-ethereum.git)
cd go-ethereum
make geth
./build/bin/geth version
```

### 4.3 Installation de Rust et compilation de Lighthouse
Installation de la toolchain Rust via `rustup`, puis clonage et compilation de Lighthouse :

```bash
curl --proto '=https' --tlsv1.2 -sSf [https://sh.rustup.rs](https://sh.rustup.rs) | sh -s -- -y
source "$HOME/.cargo/env"
rustc --version

# Compilation de Lighthouse
cd /data/src
git clone [https://github.com/sigp/lighthouse.git](https://github.com/sigp/lighthouse.git)
cd lighthouse
make
lighthouse --version
```

---

## 5. Service Configuration & Auto-start

Les deux clients sont exécutés en arrière-plan via deux unités `systemd` dédiées afin d'assurer le redémarrage automatique en cas d'erreur (`Restart=on-failure`) et au boot de la machine.

### Service Geth (`/etc/systemd/system/geth.service`)
```ini
[Unit]
Description=Ethereum Geth Execution Client
After=network-online.target local-fs.target
Wants=network-online.target

[Service]
Type=simple
Restart=on-failure
RestartSec=5
ExecStart=/data/src/go-ethereum/build/bin/geth \
  --mainnet \
  --datadir /data/geth \
  --authrpc.addr 127.0.0.1 \
  --authrpc.port 8551 \
  --authrpc.jwtsecret /data/jwt.hex \
  --http \
  --http.addr 0.0.0.0 \
  --http.port 8545 \
  --http.api eth,web3

[Install]
WantedBy=multi-user.target
```

### Service Lighthouse (`/etc/systemd/system/lighthouse.service`)
```ini
[Unit]
Description=Ethereum Lighthouse Consensus Client
After=network-online.target geth.service
Wants=network-online.target

[Service]
Type=simple
Restart=on-failure
RestartSec=5
ExecStart=/root/.cargo/bin/lighthouse bn \
  --network mainnet \
  --datadir /data/lighthouse \
  --execution-endpoint [http://127.0.0.1:8551](http://127.0.0.1:8551) \
  --execution-jwt /data/jwt.hex \
  --checkpoint-sync-url [https://mainnet.checkpoint.sigp.io](https://mainnet.checkpoint.sigp.io) \
  --http

[Install]
WantedBy=multi-user.target
```

### Activation et test de redémarrage
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now geth lighthouse

# Test de persistance après redémarrage complet du VPS
sudo reboot
# Après reconnexion :
df -h /data
systemctl status geth lighthouse --no-pager
```

---

## 6. RPC Endpoint Security
* **Authentification Engine API (port `8551`) :** la communication interne entre Geth et Lighthouse est strictement limitée à la boucle locale (`127.0.0.1:8551`) et authentifiée par le secret partagé `/data/jwt.hex` (permissions `600`).
* **Surface d'attaque JSON-RPC réduite (port `8545`) :** seuls les namespaces non privilégiés `eth` et `web3` sont activés (`--http.api eth,web3`). Les modules sensibles (`admin`, `debug`, `personal`, `txpool`) restent désactivés.
* **Filtrage réseau :** Geth étant configuré pour écouter sur `0.0.0.0:8545` (IPv4), le port `8545` ne doit pas être laissé ouvert publiquement sur Internet. Seuls les ports P2P (`30303` TCP/UDP pour Geth, `9000` TCP/UDP pour Lighthouse) et SSH sont exposés au niveau du pare-feu, les appels RPC étant effectués en local ou via tunnel SSH.
* **Vérification locale du endpoint :**

```bash
curl -X POST -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_syncing","params":[],"id":1}' \
  [http://127.0.0.1:8545](http://127.0.0.1:8545)
```

---

## 7. Troubleshooting
* **Saturation du disque système (`/dev/sda1` à 100 %) :** la compilation et les premiers blocs ont saturé la partition racine. Résolu en nettoyant le disque principal et en déplaçant l'ensemble des sources et des répertoires `--datadir` vers `/data` (`/dev/sdb`).
* **Erreur `203/EXEC` après redémarrage :** le montage de `/data` n'était pas persistant, rendant les binaires introuvables au lancement des services `systemd`. Résolu en ajoutant le montage persistant dans `/etc/fstab` puis en vérifiant par un reboot complet.
* **Erreur `cURL (7) Failed to connect` sur `localhost` :** `localhost` résolvait par défaut vers l'adresse IPv6 `::1` alors que Geth écoutait uniquement en IPv4 (`0.0.0.0`). Résolu en ciblant explicitement `http://127.0.0.1:8545`.
