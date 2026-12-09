
## 4. Activation du mode IPS

Cette étape permet de configurer Suricata pour inspecter le trafic transmis par nftables à travers NFQUEUE.

### 4.1. Vérifier le support NFQUEUE

Avant l'activation, vérifier que Suricata dispose du support NFQUEUE :

```bash
sudo suricata --build-info
```

Rechercher la présence du support NFQ/NFQUEUE dans les informations de compilation.

Ce support est nécessaire pour permettre à Suricata de recevoir les paquets transmis par le noyau Linux à travers NFQUEUE.

### 4.2. Configurer le démarrage de Suricata

Créer le répertoire de surcharge systemd s'il n'existe pas :

```bash
sudo mkdir -p /etc/systemd/system/suricata.service.d/
```

Créer ou modifier le fichier de configuration :

```bash
sudo nano /etc/systemd/system/suricata.service.d/override.conf
```

Ajouter la configuration suivante :

```ini
[Service]
ExecStart=
ExecStart=/usr/bin/suricata -D -q 0 -c /etc/suricata/suricata.yaml --pidfile /run/suricata.pid
```

Explication des principaux paramètres :

- `ExecStart=` : réinitialise la commande de démarrage définie dans le service d'origine.
- `-D` : lance Suricata en arrière-plan.
- `-q 0` : place Suricata en écoute sur la file NFQUEUE numéro 0.
- `-c` : indique le fichier de configuration principal.
- `--pidfile` : définit le chemin du fichier contenant l'identifiant du processus Suricata.

### 4.3. Recharger systemd et redémarrer Suricata

Prendre en compte la nouvelle configuration :

```bash
sudo systemctl daemon-reload
```

Redémarrer Suricata :

```bash
sudo systemctl restart suricata
```

Activer le démarrage automatique du service :

```bash
sudo systemctl enable suricata
```

Ces commandes permettent à systemd de prendre en compte la surcharge et de démarrer Suricata avec les nouveaux paramètres.

### 4.4. Vérifier l'activation

Vérifier que la configuration Suricata est valide :

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

Cette commande vérifie la syntaxe et la validité de la configuration sans démarrer le moteur de détection.

Vérifier l'état du service :

```bash
sudo systemctl status suricata
```

Consulter les statistiques des règles chargées :

```bash
sudo suricatasc -c ruleset-stats
```

Cette dernière commande permet notamment de consulter le nombre de règles chargées et de vérifier si des erreurs de chargement sont signalées.

### 4.5. Fichier de règles personnalisées

Les règles propres au laboratoire sont enregistrées dans :

`/var/lib/suricata/rules/mini-soc.rules`

Elles permettent de définir les comportements à détecter ou à bloquer.

Deux actions principales sont utilisées :

- `alert` : génère une alerte lorsqu'une règle correspond au trafic.
- `drop` : bloque les paquets correspondants lorsque Suricata fonctionne en mode IPS avec NFQUEUE.

Les règles sont organisées selon les activités surveillées dans le laboratoire, notamment les activités de reconnaissance réseau et certaines attaques web.

### 4.6. Rôle de nftables dans l'inspection

L'activation de Suricata avec l'option `-q 0` ne suffit pas à lui transmettre le trafic réseau.

Il faut également configurer nftables pour envoyer les paquets concernés vers la file NFQUEUE numéro `0`.

Dans ce laboratoire, les règles nftables prennent en charge le trafic transféré entre la machine de test et le serveur DVWA.

La configuration de ces règles est présentée dans la section [nftables](../nftables/README.md).
