
# Lightweight Mini-SOC – IPS & Fail2ban

## Présentation

Ce projet est la deuxième phase de développement de mon laboratoire Mini-SOC basé sur des outils open source.

Après une première étape consacrée à la détection et à la supervision réseau avec Suricata IDS et EveBox, cette nouvelle phase introduit la prévention des intrusions avec Suricata IPS et la réponse automatisée avec Fail2ban.

L'objectif est de construire progressivement un environnement léger permettant de détecter, bloquer et suivre certaines activités suspectes, tout en conservant une approche orientée SOC.

## Continuité du projet

Ce dépôt fait suite au premier projet :

**[Lightweight-Mini-SOC-SURICATA](https://github.com/Ghost-mind3/Lightweight-Mini-SOC-SURICATA)**

La première phase était principalement consacrée à :
- La surveillance du trafic réseau.
- La détection d'activités suspectes avec Suricata IDS.
- La visualisation et l'analyse des alertes avec EveBox.

Cette deuxième phase poursuit le développement du laboratoire en ajoutant des mécanismes de prévention et de réponse aux incidents.

## Architecture du projet

Le laboratoire repose sur une machine Debian qui assure l'inspection du trafic réseau, le blocage de certaines activités et la gestion de réponses automatisées.

```mermaid
flowchart TD
    A["Réseau de test"] --> B["nftables / NFQUEUE"]
    B --> C["Suricata IPS"]

    C -->|Trafic autorisé| D["Destination réseau"]
    C -->|Trafic bloqué| E["Blocage du trafic"]

    F["Journaux système"] --> G["Fail2ban"]
    G --> H["nftables"]
    H --> I["Bannissement IP"]

    C --> J["eve.json"]
    J --> K["EveBox"]
    K --> L["Visualisation des événements"]
```

### Rôle des composants

| Composant | Rôle dans le Mini-SOC |
|---|---|
| Suricata IPS | Inspection du trafic et prévention des intrusions |
| nftables | Filtrage réseau et gestion des files NFQUEUE |
| NFQUEUE | Transmission du trafic sélectionné à Suricata |
| Fail2ban | Détection d'échecs répétés et bannissement d'adresses IP |
| EveBox | Visualisation et analyse des événements Suricata |

## Objectifs

- Mettre en place Suricata en mode IPS.
- Bloquer certains trafics correspondant aux règles de prévention configurées.
- Intégrer Suricata à nftables avec NFQUEUE.
- Automatiser certaines réponses aux incidents avec Fail2ban.
- Conserver une visibilité sur les événements de sécurité avec EveBox.
- Tester les mécanismes de détection, de blocage et de bannissement dans un environnement contrôlé.

## Organisation du projet

```text
Lightweight-Mini-SOC-IPS-FAIL2BAN/
│
├── README.md
│
├── docs/
│   ├── architecture/
│   │   ├── README.md
│   │   └── screenshots/
│   └── screenshots/
│
├── suricata-ips/
│   ├── README.md
│   ├── configuration/
│   ├── rules/
│   └── screenshots/
│
├── nftables/
│   ├── README.md
│   ├── configuration/
│   └── screenshots/
│
├── fail2ban/
│   ├── README.md
│   ├── configuration/
│   └── screenshots/
│
├── evebox/
│   ├── README.md
│   └── screenshots/
│
└── tests/
    ├── README.md
    ├── suricata-ips/
    ├── fail2ban/
    └── screenshots/
```

## Documentation

Chaque partie du laboratoire dispose de sa propre documentation :

- [Architecture du laboratoire](docs/architecture/README.md)
- [Suricata IPS](suricata-ips/README.md)
- [nftables et NFQUEUE](nftables/README.md)
- [Fail2ban](fail2ban/README.md)
- [EveBox](evebox/README.md)
- [Tests et validations](tests/README.md)

## Tests et validation

Les composants sont testés à travers différents scénarios dans un environnement contrôlé.

Les vérifications portent notamment sur :

- La détection et le blocage de certaines activités réseau par Suricata IPS.
- Le passage du trafic dans les files NFQUEUE.
- La détection d'échecs d'authentification SSH par Fail2ban.
- Les événements générés et leur consultation dans EveBox.

Les résultats et les captures d'écran seront présentés dans les sections de test correspondantes.

## Limites du laboratoire

Ce projet est un environnement expérimental destiné à comprendre certains mécanismes utilisés dans les opérations SOC.

Il ne constitue pas un SOC complet ni une solution directement destinée à la production.

Les capacités de détection et de prévention dépendent des règles configurées. Les réponses automatisées sont limitées aux services et scénarios intégrés au laboratoire.

## Approche du projet

Le développement suit une démarche pratique :

1. Configurer les outils de sécurité.
2. Définir les règles de détection et de prévention.
3. Simuler des activités suspectes.
4. Observer les alertes et les réponses appliquées.
5. Vérifier les résultats et documenter les limites.

L'objectif est de comprendre comment plusieurs outils open source peuvent fonctionner ensemble pour contribuer à la détection, à la prévention et à la réponse aux incidents dans un Mini-SOC léger.
