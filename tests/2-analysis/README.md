
# Analyse des alertes

## 1. Présentation

Après la détection des activités suspectes, l'étape suivante consiste à examiner les alertes générées par Suricata.

Dans ce Mini-SOC, EveBox est utilisé pour consulter les événements enregistrés dans le fichier `eve.json`.

Cette interface facilite la lecture des alertes et permet d'obtenir des informations utiles pour comprendre les activités détectées.

## 2. Consultation des alertes avec EveBox

EveBox centralise l'affichage des événements transmis par Suricata.

Le tableau de bord permet d'avoir une vue générale des alertes disponibles.

**Capture du tableau de bord :**

![Tableau de bord EveBox](screenshot/evebox-analysis-dashboard.png)

## 3. Liste des alertes

Les événements détectés par Suricata sont consultables depuis l'interface EveBox.

Cette vue permet notamment de retrouver les alertes et de repérer les différentes activités signalées par les règles de détection.

**Capture de la liste des alertes :**

![Liste des alertes EveBox](screenshot/alerts-list.png)

## 4. Consultation des détails d'une alerte

Chaque événement contient des informations permettant de mieux comprendre l'activité détectée.

Selon le type d'événement, on peut notamment examiner :

- La date et l'heure de détection.
- L'adresse IP source.
- L'adresse IP de destination.
- Le protocole utilisé.
- Le message associé à la règle Suricata.
- L'identifiant de la signature (SID).

Ces informations constituent une première base pour comprendre l'événement et préparer une investigation plus approfondie.

**Capture des détails d'une alerte :**

![Détails d'une alerte](screenshot/alert-details.png)

## 5. Bilan

EveBox facilite la consultation des événements générés par Suricata et permet d'obtenir une première compréhension des activités détectées.

Cette étape prépare l'investigation, qui consiste à approfondir un événement en examinant les journaux et les informations techniques disponibles.

---

[Étape suivante : Investigation](../investigation/README.md)

