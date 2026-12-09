
# Investigation des événements

## 1. Présentation

Après la consultation des alertes, l'investigation consiste à approfondir les événements afin de mieux comprendre les activités observées.

Dans ce Mini-SOC, cette étape s'appuie sur EveBox, qui permet de consulter les événements générés par Suricata, d'examiner leurs informations détaillées et de mettre en relation plusieurs alertes.

## 2. Vue globale de l'investigation

EveBox propose plusieurs indicateurs permettant d'avoir une vue d'ensemble des activités observées :

- Catégories des alertes.
- Protocoles concernés.
- Tactiques et techniques MITRE ATT&CK.
- Types de systèmes ciblés.
- Niveaux de sévérité.
- Adresses IP sources et destinations les plus présentes dans les alertes.

Ces informations facilitent l'identification des principales activités et des systèmes concernés.

**Vue globale des statistiques dans EveBox :**

![Vue globale de l'investigation](screenshot/evebox-investigation.png)

## 3. Étude d'un événement

Pour illustrer concrètement le travail d'investigation, un événement détecté pendant les tests a été sélectionné dans EveBox.

**Alerte étudiée :**

`ET WEB_SERVER /etc/passwd Detected in URI`

### 3.1 Identification de l'activité

L'événement concerne une requête HTTP provenant de la machine de test `192.168.177.10` vers le serveur DVWA `192.168.28.10`.

Les informations HTTP indiquent l'utilisation de SQLmap comme User-Agent.

### 3.2 Examen de la requête

L'URL enregistrée contient plusieurs éléments associés à des tentatives d'injection SQL, de XSS et d'accès à des ressources sensibles.

L'examen de cette requête permet de comprendre pourquoi plusieurs règles Suricata ont été déclenchées.

### 3.3 Mise en relation des alertes

L'événement sélectionné appartient à un flux ayant généré sept alertes Suricata.

Ces alertes concernent notamment des tentatives d'injection SQL, une référence à `/etc/passwd`, une tentative XSS et l'utilisation de SQLmap.

Le rapprochement de ces alertes permet de mieux comprendre le comportement observé au cours du test.

### 3.4 Vérification de l'action

Le champ `action` de l'événement indique `allowed`.

Cela signifie que le trafic associé à cet événement a été autorisé. La détection d'une tentative ne signifie pas nécessairement que l'exploitation a réussi.

**Capture de l'événement et de ses informations détaillées dans EveBox :**

![Investigation d'un événement dans EveBox](screenshot/event-investigation.png)


## 4. Bilan

Cette investigation montre comment les informations disponibles dans EveBox peuvent être utilisées pour approfondir une alerte.

L'examen de la source, de la destination, du User-Agent, de la requête HTTP et des alertes associées permet de mieux comprendre l'activité détectée.

Les informations recueillies durant cette étape serviront de base aux prochaines expériences consacrées à la réponse aux incidents :

- Le blocage du trafic avec Suricata en mode IPS.
- Le bannissement des adresses IP avec Fail2ban.

Ces mécanismes seront testés séparément afin de vérifier leur fonctionnement et leur contribution à la réponse aux activités suspectes.

---



