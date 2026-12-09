
# Tests du Mini-SOC

## 1. Présentation

Cette partie présente les différents tests réalisés pour vérifier le fonctionnement du Mini-SOC.

L'objectif est de montrer comment les outils mis en place permettent de repérer des activités suspectes, de consulter les alertes, de mieux comprendre les incidents et d'appliquer des mesures de protection.

Les tests sont réalisés dans un environnement virtualisé à partir de plusieurs scénarios réseau et web.

## 2. Architecture de la chaîne de sécurité

Le schéma suivant présente le fonctionnement général du Mini-SOC et le rôle de chaque composant dans le traitement des activités suspectes.

```mermaid
flowchart TD
    A["Machine de test<br/>Activités réseau et web"] --> B["nftables<br/>Filtrage et transfert du trafic"]
    B --> C["NFQUEUE<br/>Transmission des paquets"]
    C --> D["Suricata IDS / IPS<br/>Détection et blocage"]

    D -->|Événements| E["eve.json"]
    E --> F["EveBox<br/>Consultation des alertes"]
    F --> G["Analyse et compréhension<br/>des activités détectées"]

    D -->|Trafic autorisé| H["Serveur cible<br/>DVWA"]
    D -->|Trafic bloqué| I["Blocage du trafic"]

    J["Journaux SSH"] --> K["Fail2ban<br/>Surveillance des échecs"]
    K --> L["nftables<br/>Bannissement des adresses IP"]

    G --> M["Réponse aux incidents"]
    L --> M
    I --> M
```

Cette architecture permet de distinguer les différentes fonctions :

- **nftables et NFQUEUE** : transmettent le trafic sélectionné à Suricata.
- **Suricata** : détecte les activités suspectes et bloque les paquets correspondant aux règles IPS.
- **EveBox** : permet de consulter les événements générés par Suricata.
- **Fail2ban** : surveille les échecs de connexion SSH et applique des bannissements avec nftables.

## 3. Détection

Cette étape consiste à lancer différentes activités sur le réseau et les services web pour vérifier si Suricata arrive à les détecter.

Les scénarios réalisés comprennent :

- Scan de ports avec Nmap.
- Tentatives de connexion SSH répétées.
- Requêtes DNS anormalement longues.
- Recherche de répertoires web.
- Tentatives d'injection SQL.
- Détection de l'utilisation de SQLmap.

[Voir les tests de détection](detection/README.md)

## 4. Analyse des alertes

Après la détection, les alertes générées par Suricata sont consultées dans EveBox.

Cette étape permet de voir :

- Quel type d'activité a été détecté.
- Quelle machine est à l'origine de l'activité.
- Quelle machine est concernée.
- Quel service a été ciblé.
- Quelles informations sont disponibles dans l'alerte.

L'objectif est de comprendre ce qui s'est passé à partir des informations collectées.

[Voir l'analyse des alertes](analysis/README.md)

## 5. Compréhension des incidents

Cette partie consiste à examiner plus en détail certaines alertes pour comprendre les activités observées.

À partir des journaux et des événements disponibles, nous cherchons notamment à identifier :

- L'origine de l'activité.
- La cible concernée.
- Les actions observées.
- Les informations permettant de mieux comprendre l'incident.

Un exemple d'attaque web sera utilisé pour illustrer cette étape.

[Voir les investigations](investigation/README.md)

## 6. Réponse aux incidents

Après avoir identifié une activité suspecte, le Mini-SOC dispose de deux mécanismes pour agir.

**Suricata IPS**

Il permet de bloquer certains trafics correspondant aux règles configurées.

**Fail2ban**

Il surveille les tentatives de connexion SSH et peut bannir une adresse IP après plusieurs échecs d'authentification.

Les résultats de ces actions seront présentés à partir des journaux et des règles nftables.

[Voir les tests de réponse](response/README.md)

## 7. Limites du laboratoire

Ce projet permet de mettre en pratique plusieurs activités réalisées dans un SOC, mais il reste un laboratoire à petite échelle.

Ses principales limites sont :

- Les détections dépendent des règles configurées.
- EveBox permet de consulter les alertes, mais ne remplace pas une solution SIEM complète.
- L'analyse dépend des informations conservées dans les journaux.
- Les actions de réponse sont limitées aux possibilités de Suricata IPS et Fail2ban.
- Les tests sont réalisés dans un réseau virtualisé et contrôlé.
- Le laboratoire ne dispose pas d'un système complet de gestion et de suivi des incidents.

## 8. Conclusion

Ce Mini-SOC permet de découvrir et de mettre en pratique plusieurs étapes importantes du travail d'un SOC : repérer les activités suspectes, analyser les alertes, comprendre les incidents et appliquer des mesures de protection.

L'ensemble repose sur des outils open source et une architecture légère, avec pour objectif de proposer une alternative simple à reproduire et à expérimenter.

Ce laboratoire constitue une base d'apprentissage et ne prétend pas remplacer un SOC professionnel.
```
