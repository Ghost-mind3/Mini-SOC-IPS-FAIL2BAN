
# Détection des activités suspectes

## 1. Présentation

Cette partie présente les différents scénarios utilisés pour vérifier la capacité de Suricata à détecter des activités suspectes sur le réseau et les services web.

Des règles personnalisées ont été ajoutées pour identifier plusieurs comportements pouvant être associés à des activités malveillantes.

Les tests sont réalisés depuis la machine de test vers les services surveillés par le Mini-SOC. Les alertes générées par Suricata sont consultées dans le fichier `fast.log`.

## 2. Scénarios de détection

| N° | Scénario | Objectif |
|---|---|---|
| 01 | Scan de ports Nmap | Repérer une activité de reconnaissance réseau. |
| 02 | Connexions SSH répétées | Identifier des connexions répétées vers le service SSH. |
| 03 | Énumération web avec Gobuster | Détecter la recherche de répertoires et de fichiers sur le serveur web. |
| 04 | Injection SQL | Identifier une tentative d'injection SQL. |
| 05 | User-Agent SQLmap | Repérer les requêtes utilisant un User-Agent associé à SQLmap. |

## 3. Résultats des détections

### 3.1 Scan de ports Nmap

**Objectif :** Repérer une activité de reconnaissance réseau pouvant être utilisée pour identifier les services accessibles sur une machine cible.

Un scan de ports est lancé depuis la machine de test vers le réseau cible. Suricata analyse le trafic et génère une alerte lorsque l'activité correspond à la règle configurée.

**Capture de la détection :**

![Détection du scan Nmap](screenshot/nmap-detection.png)

### 3.2 Connexions SSH répétées

**Objectif :** Identifier une activité caractérisée par des connexions répétées vers le service SSH.

Le scénario permet de vérifier si Suricata repère les connexions répétées provenant d'une même adresse IP.

**Capture de la détection :**

![Détection des connexions SSH répétées](screenshot/ssh-detection.png)

### 3.3 Énumération web avec Gobuster

**Objectif :** Détecter les tentatives de recherche de répertoires et de fichiers sur le serveur web.

Le test est réalisé avec Gobuster depuis la machine de test, en ciblant l'application DVWA hébergée sur le serveur cible.

Commande utilisée :

```bash
gobuster dir -u http://192.168.28.10/DVWA/ -w web-paths.txt -t 3
```

Suricata analyse les requêtes HTTP générées et déclenche une alerte lorsque celles-ci correspondent à la règle de détection configurée.

**Capture de la détection :**

![Détection de l'énumération web](screenshot/web-enumeration.png)

### 3.4 Injection SQL

**Objectif :** Identifier une tentative d'injection SQL dans une requête HTTP.

Une requête de test contenant une séquence `UNION SELECT` est envoyée vers l'application DVWA. Suricata analyse la requête et génère une alerte lorsque celle-ci correspond à la règle configurée.

**Capture de la détection :**

![Détection d'une tentative d'injection SQL](screenshot/sql-injection-detection.png)

### 3.5 User-Agent SQLmap

**Objectif :** Repérer les requêtes HTTP utilisant un User-Agent associé à l'outil SQLmap.

Ce scénario permet de vérifier la détection d'une requête dont le User-Agent correspond au motif défini dans la règle personnalisée.

**Capture de la détection :**

![Détection du User-Agent SQLmap](screenshot/sqlmap-detection.png)

## 4. Bilan

Ces cinq scénarios permettent de vérifier la capacité de Suricata à identifier différentes activités suspectes, notamment la reconnaissance réseau, les connexions SSH répétées et certaines tentatives visant les services web.

Les alertes générées constituent le point de départ des étapes suivantes du Mini-SOC :

- **Analyse :** examiner les informations contenues dans les alertes à l'aide d'EveBox.
- **Investigation :** approfondir les événements à partir des journaux de Suricata, notamment `eve.json`.
- **Réponse aux incidents :** étudier les mécanismes de blocage avec Suricata en mode IPS et Fail2ban.

---

[Étape suivante : Analyse des alertes](../analysis/README.md)

