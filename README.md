# Ethereum Full Node Deployment (Geth + Lighthouse)

## 1. Project Overview & Environment
Déploiement d'un nœud Ethereum complet (**Execution Layer + Consensus Layer**) sur le mainnet depuis un VPS OVH, avec compilation des deux clients depuis leurs sources, stockage dédié sur `/data` et gestion automatique via `systemd`.

| Paramètre | Valeur |
| :--- | :--- |
| **Serveur** | VPS OVH (`vps-d2d98f1b.vps.ovh.net`), utilisateur `adm-mesifi` |
| **Ressources** | Debian Linux, 8 vCPU, 22 Go RAM |
| **Stockage** | Disque système `/dev/sda1` (~200 Go) + volume additionnel `/dev/sdb` (1 To) monté sur `/data` |
| **Execution Client** | Geth `v1.17.11-unstable-a0cba163-20261029` (compilé avec Go `1.25.0`, base Pebble) |
| **Consensus Client** | Lighthouse `v8.3.2` (compilé en Rust via Cargo, avec `--checkpoint-sync-url`) |

---

## 2. Client Selection
* **Execution Client — Geth (`go-ethereum`) :** choisi pour sa robustesse, son adoption majoritaire sur le réseau et sa compatibilité éprouvée.
* **Consensus Client — Lighthouse :** choisi pour ses performances en Rust, son empreinte mémoire maîtrisée et le support du `--checkpoint-sync-url` pour une synchronisation rapide du Beacon Node.

---

## 3. System Requirements & Storage Configuration
* **Contrainte matérielle rencontrée :** le VPS ne disposait que d'un disque additionnel de 1 To (`/dev/sdb`), inférieur aux 2 To recommandés.
* **Solution mise en place :**
  1. Formatage du volume additionnel en `ext4` (`sudo mkfs.ext4 /dev/sdb`) et montage sur `/data`.
  2. Ajout du montage persistant dans `/etc/fstab` afin de garantir la disponibilité du volume après chaque redémarrage.
  3. Organisation de l'ensemble du déploiement sous `/data` :
     * Sources Geth : `/data/go-ethereum`
     * Sources Lighthouse : `/data/lighthouse`
     * Données Execution / Consensus : `/data/ethereum/execution` et `/data/ethereum/consensus`
     * Secret JWT Engine API : `/data/ethereum/jwt.hex`

---

## 4. Step-by-Step Installation & Compilation

### 4.1 Prérequis système et génération du secret JWT
Installation des dépendances de build et création du secret partagé `jwt.hex` pour l'authentification Engine API entre Geth et Lighthouse :

```bash
sudo apt update && sudo apt install -y build-essential git curl cmake pkg-config libssl-dev clang protobuf-compiler
sudo mkdir -p /data/ethereum/execution /data/ethereum/consensus
openssl rand -hex 32 | tr -d "\n" | sudo tee /data/ethereum/jwt.hex > /dev/null
sudo chmod 600 /data/ethereum/jwt.hex
```

### 4.2 Installation de Go et compilation de Geth
Installation de Go (`1.25.0`), puis clonage et compilation de `go-ethereum` dans `/data/go-ethereum` :

```bash
cd /data
git clone [https://github.com/ethereum/go-ethereum.git](https://github.com/ethereum/go-ethereum.git)
cd /data/go-ethereum
make geth
```

![Compilation de Geth depuis les sources](screenshots/03-build-geth.png)
*Achèvement de la compilation du client d'exécution Geth (`./build/bin/geth`) depuis le code source.*

### 4.3 Installation de Rust et compilation de Lighthouse
Installation de la toolchain Rust via `rustup`, puis clonage et compilation en mode `release` dans `/data/lighthouse` (`8m 50s`), installant le binaire dans `/home/adm-mesifi/.cargo/bin/lighthouse` :

```bash
curl --proto '=https' --tlsv1.2 -sSf [https://sh.rustup.rs](https://sh.rustup.rs) | sh -s -- -y
source "$HOME/.cargo/env"

cd /data
git clone [https://github.com/sigp/lighthouse.git](https://github.com/sigp/lighthouse.git)
cd /data/lighthouse
make
```

![Compilation de Lighthouse via Cargo](screenshots/05-build-lighthouse.png)
*Achèvement de la compilation `release` et installation de `lighthouse v8.3.2`.*

---

## 5. Service Configuration & Auto-start

Les deux clients sont exécutés en tant que services `systemd` activés au démarrage (`enabled`) avec relance automatique (`Restart=on-failure`). Les fichiers complets sont disponibles dans le dépôt : [`geth.service`](./geth.service) et [`lighthouse.service`](./lighthouse.service).

### `geth.service`
```ini
[Unit]
Description=Geth Execution Client
After=network.target

[Service]
User=adm-mesifi
Type=simple
ExecStart=/data/go-ethereum/build/bin/geth --datadir /data/ethereum/execution --mainnet --http --http.addr 0.0.0.0 --http.api eth,web3 --ws --ws.addr 0.0.0.0 --ws.api eth,web3 --authrpc.jwtsecret /data/ethereum/jwt.hex
Restart=on-failure
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

### `lighthouse.service`
```ini
[Unit]
Description=Lighthouse Consensus Client
After=network.target geth.service

[Service]
User=adm-mesifi
Type=simple
ExecStart=/home/adm-mesifi/.cargo/bin/lighthouse beacon_node --datadir /data/ethereum/consensus --network mainnet --execution-endpoint http://localhost:8551 --execution-jwt /data/ethereum/jwt.hex --checkpoint-sync-url [https://mainnet.checkpoint.sigp.io](https://mainnet.checkpoint.sigp.io)
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### Activation et validation après redémarrage
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now geth lighthouse
sudo reboot
# Après reconnexion :
systemctl status geth lighthouse
```

![Statut systemd de Geth et Lighthouse](screenshots/06-systemd-status.png)
*Statut `active (running)` et `enabled` des services `geth.service` (PID 957, base Pebble) et `lighthouse.service` (PID 958) le 29 octobre 2026 à 15h33 CET, validant la reprise automatique.*

---

## 6. Synchronization Monitoring

Les journaux `journalctl -u geth` confirment la communication Engine API avec Lighthouse (`Forkchoice requested sync to new head` jusqu'au bloc `26,299,032`), la découverte de pairs (`peercount=16–17`) et le téléchargement actif des en-têtes beacon (`Syncing beacon headers`) :

![Journaux de synchronisation Geth](screenshots/04-sync-geth.png)
*Suivi de l'avancée de la synchronisation mainnet dans les journaux d'exécution de Geth.*

> **Note sur l'état final :** le VPS OVH utilisé durant le TP n'est plus accessible au moment du rendu (`Network is unreachable`), il n'est donc pas possible d'effectuer de nouveau relevé RPC pour confirmer l'achèvement complet de la synchronisation au-delà des captures ci-dessus.

---

## 7. RPC Endpoint & Security
* **Authentification Engine API (`8551`) :** la liaison locale entre Lighthouse et Geth (`http://localhost:8551`) est protégée par le secret partagé `/data/ethereum/jwt.hex` (permissions `600`).
* **Surface d'attaque JSON-RPC réduite (`8545` HTTP / `8546` WebSocket) :** seuls les namespaces non privilégiés `eth` et `web3` sont activés (`--http.api eth,web3 --ws.api eth,web3`). Les modules sensibles (`admin`, `debug`, `personal`) restent désactivés.
* **Restriction réseau :** les interfaces HTTP et WebSocket écoutant sur `0.0.0.0`, leur accès doit être filtré au niveau du pare-feu (ou restreint via tunnel SSH / reverse proxy authentifié) pour ne laisser publics que les ports P2P.

### Test fonctionnel du endpoint JSON-RPC
```bash
curl -X POST -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"web3_clientVersion","params":[],"id":1}' \
  [http://127.0.0.1:8545](http://127.0.0.1:8545)
```

![Test cURL du endpoint JSON-RPC](screenshots/01-rpc.png)
*Réponse positive du point d'accès JSON-RPC local : `Geth/v1.17.11-unstable-a0cba163-20261029/linux-amd64/go1.25.0`.*

---

## 8. Troubleshooting
* **Saturation du disque principal (`/dev/sda1` à 100 %) :** la compilation et les premiers blocs ont saturé la partition système. Résolu en libérant l'espace et en déplaçant l'ensemble des sources et répertoires `--datadir` vers `/data` (`/dev/sdb`).
* **Erreur `203/EXEC` au redémarrage :** le montage de `/data` n'étant pas persistant, rendant `/data/go-ethereum/build/bin/geth` introuvable après reboot. Résolu en ajoutant le volume dans `/etc/fstab`.
* **Erreur `cURL (7)` sur `localhost` :** `localhost` résolvait par défaut en IPv6 (`::1`) alors que Geth écoutait en IPv4 (`0.0.0.0`). Résolu en forçant `http://127.0.0.1:8545`.
