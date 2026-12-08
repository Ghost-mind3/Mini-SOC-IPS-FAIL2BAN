
# Architecture du laboratoire

## 1. Environnement

Le laboratoire est déployé sous VMware Workstation et repose sur trois machines virtuelles.

- **Mini-SOC :** machine Debian dédiée à la supervision, à la prévention et à la réponse aux incidents.
- **Machine de test :** utilisée pour générer du trafic et simuler des activités suspectes.
- **Serveur cible :** machine Debian hébergeant l'application DVWA pour les tests de sécurité web.

## 2. Réseaux et interfaces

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

## 3. Architecture réseau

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
    end

    subgraph T["Réseau de test - 192.168.177.0/24"]
        TEST["Machine de test<br/>192.168.177.10"]
    end

    subgraph C["Réseau cible - 192.168.28.0/24"]
        DVWA["Serveur DVWA<br/>192.168.28.10"]
    end

    ADMIN --> ENS33
    TEST --> ENS37
    ENS37 --> NFT
    NFT --> IPS
    IPS --> ENS38
    ENS38 --> DVWA
    FB --> NFT
    IPS --> EVE
```

## 4. Fonctionnement

Le Mini-SOC assure deux mécanismes complémentaires :

**Prévention réseau avec Suricata IPS**

1. Le trafic arrive sur l'interface `ens37`.
2. nftables transmet le trafic sélectionné à Suricata via NFQUEUE.
3. Suricata inspecte les paquets selon les règles configurées.
4. Le trafic autorisé poursuit son chemin vers le serveur cible via `ens38`.
5. Les événements sont enregistrés dans `eve.json` et consultables dans EveBox.

**Réponse automatisée avec Fail2ban**

Fail2ban surveille les journaux système. Lorsqu'un comportement correspondant aux critères configurés est détecté, il demande à nftables d'appliquer un bannissement.

## 5. Capture de l'architecture

![Architecture complète du Mini-SOC](screenshots/mini-soc-architecture.png)
