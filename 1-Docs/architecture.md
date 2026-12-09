
# Architecture du laboratoire

## 1. Origine et objectif du projet

Ce projet est né d'une volonté de construire un environnement de sécurité léger, capable de reproduire certaines activités réalisées dans un SOC.

L'idée de départ était de proposer une alternative à un laboratoire basé sur Wazuh, notamment pour les personnes disposant de machines avec peu de mémoire vive.

Le projet a été développé progressivement en privilégiant des outils open source et une configuration adaptée aux ressources disponibles.

Il est organisé en deux parties :

- **Première partie :** détection et analyse avec Suricata IDS et EveBox.
- **Deuxième partie :** blocage du trafic avec Suricata IPS et bannissement des adresses IP avec Fail2ban.

Cette deuxième partie est la continuité du premier dépôt :

[Lightweight-Mini-SOC-SURICATA](https://github.com/Ghost-mind3/Lightweight-Mini-SOC-SURICATA)

## 2. Environnement

Le laboratoire est déployé sous VMware Workstation et repose sur trois machines virtuelles.

- **Mini-SOC :** machine Debian dédiée à la supervision, à la prévention et à la réponse aux incidents.
- **Machine de test :** utilisée pour générer du trafic et simuler des activités suspectes.
- **Serveur cible :** machine Debian hébergeant l'application DVWA pour les tests de sécurité web.

### 2.1. Organisation des réseaux VMware

L'environnement utilise trois réseaux virtuels :

| Réseau | Type | Sous-réseau | Fonction |
|---|---|---|---|
| VMnet8 | NAT | 192.168.32.0/24 | Réseau de gestion |
| VMnet2 | Host-only | 192.168.177.0/24 | Réseau de test |
| VMnet3 | Host-only | 192.168.28.0/24 | Réseau cible |

Les réseaux VMnet2 et VMnet3 sont privés et permettent de séparer la machine de test du serveur DVWA.

![Configuration des réseaux virtuels VMware](screenshot/vmware-virtual-networks.png)

### 2.2. Cartes réseau du Mini-SOC

Le serveur Mini-SOC dispose de trois cartes réseau configurées dans VMware :

- Carte 1 : NAT (VMnet8).
- Carte 2 : VMnet2 (Host-only).
- Carte 3 : VMnet3 (Host-only).

![Configuration des cartes réseau de la machine Mini-SOC](screenshot/mini-soc-network-adapters.png)

## 3. Réseaux et interfaces

Le serveur Mini-SOC dispose de trois interfaces réseau.

| Interface | Adresse IP | Fonction |
|---|---|---|
| ens33 | 192.168.32.159 | Réseau de gestion |
| ens37 | 192.168.177.254 | Réseau de test |
| ens38 | 192.168.28.254 | Réseau cible |

Les autres machines utilisent les adresses suivantes :

| Machine | Adresse IP |
|---|---|
| Machine de test | 192.168.177.10 |
| Serveur DVWA | 192.168.28.10 |

Cette configuration permet au Mini-SOC de communiquer avec les deux réseaux privés et de contrôler le trafic qui les traverse.

## 4. Architecture réseau

Le Mini-SOC se positionne entre le réseau de test et le réseau cible. Il assure l'inspection du trafic et applique les règles de sécurité configurées.

```mermaid
flowchart TD
    subgraph G["Réseau de gestion - 192.168.32.0/24"]
        ADMIN["Poste d'administration"]
    end

    subgraph SOC["Serveur Mini-SOC - Debian"]
        ENS33["ens33 - 192.168.32.159"]
        ENS37["ens37 - 192.168.177.254"]
        ENS38["ens38 - 192.168.28.254"]
        IPS["Suricata IPS"]
        NFT["nftables / NFQUEUE"]
        FB["Fail2ban"]
        EVE["EveBox"]
        
        ENS37 --> NFT
        NFT --> IPS
        IPS --> ENS38
        IPS --> EVE
        FB --> NFT
    end

    subgraph T["Réseau de test - 192.168.177.0/24"]
        TEST["Machine de test<br/>192.168.177.10"]
    end

    subgraph C["Réseau cible - 192.168.28.0/24"]
        DVWA["Serveur DVWA<br/>192.168.28.10"]
    end

    ADMIN --> ENS33
    TEST --> ENS37
    ENS38 --> DVWA
```

![Architecture complète du Mini-SOC](screenshot/mini-soc-architecture.png)

## 5. Fonctionnement

Le Mini-SOC assure deux mécanismes complémentaires.

### Prévention réseau avec Suricata IPS

1. Le trafic arrive sur l'interface `ens37`.
2. nftables transmet le trafic sélectionné à Suricata via NFQUEUE.
3. Suricata inspecte les paquets selon les règles configurées.
4. Le trafic autorisé poursuit son chemin vers le serveur cible via `ens38`.
5. Les événements sont enregistrés dans `eve.json` et consultables dans EveBox.

### Réponse automatisée avec Fail2ban

Fail2ban surveille les journaux système. Lorsqu'un comportement correspondant aux critères configurés est détecté, il demande à nftables d'appliquer un bannissement temporaire de l'adresse IP concernée.

## 6. Approche SOC et limites du laboratoire

Le projet reprend quatre activités liées au fonctionnement d'un SOC :

| Étape | Outil | Utilisation |
|---|---|---|
| Détection | Suricata IDS | Repérer les activités suspectes |
| Analyse | EveBox | Consulter les alertes |
| Investigation | Suricata et EveBox | Examiner les événements et comprendre ce qui s'est passé |
| Réponse | Suricata IPS et Fail2ban | Bloquer certains trafics et bannir des adresses IP |

Il s'agit d'un laboratoire pédagogique et non d'un SOC complet. Il permet de mettre en pratique ces différentes activités sur des scénarios ciblés, mais ne dispose pas de toutes les fonctions d'une plateforme SOC professionnelle.

## 7. Documentation et ressources utilisées

La mise en place du laboratoire s'est appuyée sur les documentations officielles des outils utilisés. Elles ont servi de référence pour comprendre leur fonctionnement et réaliser les différentes configurations.

- [Documentation officielle Suricata](https://docs.suricata.io/en/latest/)
- [Suricata - Mode IPS](https://docs.suricata.io/en/latest/ips/)
- [Suricata - Configuration IPS avec NFQUEUE](https://docs.suricata.io/en/latest/ips/setting-up-ipsinline-for-linux.html)
- [Dépôt officiel Fail2ban](https://github.com/fail2ban/fail2ban)
- [Configuration Fail2ban](https://github.com/fail2ban/fail2ban/blob/master/config/jail.conf)
