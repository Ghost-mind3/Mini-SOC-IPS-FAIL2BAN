
# Réponse aux incidents

Cette partie présente les mécanismes de réponse mis en place dans le Mini-SOC. L'objectif est de vérifier comment le système réagit lorsqu'une activité suspecte est détectée.

Deux mécanismes sont utilisés :
- **Suricata IPS** : bloque certains trafics identifiés comme malveillants.
- **Fail2ban** : bannit temporairement les adresses IP à l'origine de tentatives répétées de connexion SSH échouées.

## 1. Blocage du trafic avec Suricata IPS

Suricata est configuré en mode IPS pour inspecter le trafic qui traverse le Mini-SOC et bloquer certaines requêtes correspondant aux règles configurées avec l'action `drop`.

Pour vérifier ce fonctionnement, une requête HTTP contenant une tentative d'injection SQL est envoyée depuis la machine de test vers le serveur DVWA.

### Test de blocage

La requête est générée depuis la machine de test (`192.168.177.10`) vers le serveur DVWA (`192.168.28.10`).

Suricata identifie le motif `UNION SELECT` et déclenche la règle IPS correspondante.

### Vérification dans EveBox

L'événement observé dans EveBox présente les informations suivantes :

| Élément | Valeur |
|---|---|
| Signature | SQL Injection UNION SELECT Attempt Blocked |
| SID | 10000016 |
| Action | blocked |
| Source | 192.168.177.10 |
| Destination | 192.168.28.10:80 |
| Protocole applicatif | HTTP |
| Catégorie | Web Application Attack |

L'événement indique que Suricata a appliqué l'action de blocage à la requête.

![Événement de blocage SQL Injection dans EveBox](screenshot/suricata-ips-drop.png)



![Événement de blocage SQL Injection dans EveBox](screenshot/suricata-ips-drop(1).png)



![Événement de blocage SQL Injection dans EveBox](screenshot/suricata-ips-drop(2).png)



![Événement de blocage SQL Injection dans EveBox](screenshot/suricata-ips-drop(3).png)


![Événement de blocage SQL Injection dans EveBox](screenshot/suricata-ips-drop(4).png)


## 2. Bannissement avec Fail2ban

Fail2ban surveille les journaux du service SSH afin de détecter les échecs répétés de connexion.

Dans ce laboratoire, la jail `sshd` est configurée pour bannir temporairement une adresse IP après cinq tentatives échouées dans la période définie.

### Lancement du test

Depuis la machine de test (`192.168.177.10`), Hydra est utilisé pour effectuer plusieurs tentatives de connexion SSH vers le Mini-SOC (`192.168.32.159`).

```bash
hydra -l admin -P passwords.txt -V ssh://192.168.32.159
```

### Vérification du bannissement

Sur le Mini-SOC, le statut de la jail SSH est consulté :

```bash
sudo fail2ban-client status sshd
```

Résultat observé :

```text
Status for the jail: sshd
|- Filter
|  |- Currently failed: 1
|  |- Total failed: 17
|  `- Journal matches: _SYSTEMD_UNIT=ssh.service + _COMM=sshd
`- Actions
   |- Currently banned: 1
   |- Total banned: 1
   `- Banned IP list: 192.168.177.10
```

Fail2ban indique un bannissement actif. L'adresse IP de la machine de test apparaît dans la liste des adresses bannies.

![Statut de Fail2ban montrant l'adresse IP bannie](screenshot/fail2ban-status.png)

### Bannissement de la machine de test

La capture suivante montre la machine de test (`192.168.177.10`) identifiée comme adresse bannie par Fail2ban.

![Bannissement de la machine de test par Fail2ban](screenshot/fail2ban-banned-host.png)

### Vérification de la connexion SSH

Lors du test, Hydra retourne également le message suivant :

```text
[ERROR] could not connect to ssh://192.168.32.159:22 - Connection refused
```

Ce résultat est cohérent avec le bannissement actif signalé par Fail2ban. La preuve principale du bannissement reste le statut de la jail SSH.

### Résultat

Le test confirme que Fail2ban détecte les échecs répétés de connexion SSH et bannit temporairement l'adresse IP à l'origine des tentatives.

L'action `nftables` permet d'appliquer ce bannissement au niveau du filtrage réseau.

## 3. Bilan

Les tests réalisés montrent deux formes de réponse complémentaires dans le Mini-SOC :

- **Suricata IPS** intervient directement sur le trafic réseau et bloque les requêtes correspondant aux règles de prévention configurées.
- **Fail2ban** surveille les échecs d'authentification SSH et bannit temporairement les adresses IP concernées.

Ces mécanismes permettent de dépasser la simple détection d'événements. Le Mini-SOC dispose également de moyens de réponse face à certaines activités suspectes.

Ces réponses restent limitées aux scénarios et aux règles configurés dans le laboratoire. Elles ne remplacent pas une plateforme SOC complète.

