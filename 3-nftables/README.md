
# nftables

## 1. Présentation

Dans ce Mini-SOC, nftables permet de contrôler le trafic réseau et de transmettre les paquets à Suricata pour inspection.

Il joue un rôle essentiel dans le fonctionnement du mode IPS grâce à l'intégration de NFQUEUE.

## 2. Configuration du trafic

Le fichier principal de configuration est :

`/etc/nftables.conf`

Ouvrir le fichier :

```bash
sudo nano /etc/nftables.conf
```

La configuration utilisée dans ce laboratoire est la suivante :

```nft
#!/usr/sbin/nft -f

flush ruleset

table inet filter {
    chain input {
        type filter hook input priority filter;
        policy accept;
    }

    chain forward {
        type filter hook forward priority filter;
        policy accept;

        # Trafic machine de test vers DVWA
        iifname "ens37" oifname "ens38" counter queue num 0 bypass

        # Trafic retour DVWA vers machine de test
        iifname "ens38" oifname "ens37" counter queue num 0 bypass
    }

    chain output {
        type filter hook output priority filter;
        policy accept;
    }
}
```

## 3. Comprendre les règles

Les règles sont définies dans la chaîne `forward`, qui traite les paquets transférés entre les interfaces réseau.

Dans ce laboratoire :

- `ens37` reçoit le trafic provenant de la machine de test.
- `ens38` transmet le trafic vers le serveur DVWA.
- `queue num 0` envoie les paquets vers la file NFQUEUE numéro 0.
- `counter` permet de compter les paquets concernés.
- `bypass` permet au trafic de continuer si aucun processus n'écoute la file NFQUEUE.

Le trafic dans les deux sens est transmis à Suricata afin qu'il puisse inspecter les communications.

## 4. Activer nftables

Vérifier la syntaxe du fichier de configuration :

```bash
sudo nft -c -f /etc/nftables.conf
```

Si aucune erreur n'est signalée, appliquer la configuration :

```bash
sudo nft -f /etc/nftables.conf
```

Activer le service au démarrage :

```bash
sudo systemctl enable nftables
```

Démarrer le service :

```bash
sudo systemctl start nftables
```

## 5. Vérifier la configuration

Afficher les règles chargées :

```bash
sudo nft list ruleset
```

Vérifier l'état du service :

```bash
sudo systemctl status nftables
```

Consulter les compteurs de la chaîne `forward` :

```bash
sudo nft list chain inet filter forward
```

## 6. Capture de configuration

La capture suivante présente les règles nftables utilisées pour transmettre le trafic réseau à Suricata via NFQUEUE.

![Configuration nftables et intégration NFQUEUE](screenshots/nftables-config.png)

