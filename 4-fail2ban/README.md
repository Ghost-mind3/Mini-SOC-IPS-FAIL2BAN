
# Fail2ban

## 1. Présentation

Fail2ban complète le dispositif de sécurité du Mini-SOC en automatisant le bannissement des adresses IP associées à des tentatives répétées d'authentification échouées.

Dans ce laboratoire, il surveille les journaux du service SSH et utilise nftables pour appliquer les bannissements.

## 2. Configuration

Le fichier de configuration utilisé est :

`/etc/fail2ban/jail.local`

Afficher son contenu :

```bash
sudo cat /etc/fail2ban/jail.local
```

Configuration :

```ini
[DEFAULT]
# Adresses et réseau de confiance
ignoreip = 127.0.0.1/8 ::1 192.168.32.0/24
chain = f2b-chain

# Paramètres généraux de bannissement
bantime = 10m
findtime = 10m
maxretry = 5

# Utiliser nftables pour les bannissements
banaction = nftables

[sshd]
enabled = true
backend = systemd
```

## 3. Comprendre les paramètres

Les principaux paramètres utilisés sont :

| Paramètre | Rôle |
|---|---|
| `ignoreip` | Définit les adresses et réseaux exclus du bannissement. |
| `chain` | Définit le nom de la chaîne utilisée pour les bannissements. |
| `bantime` | Durée du bannissement : 10 minutes. |
| `findtime` | Période pendant laquelle les échecs sont comptabilisés : 10 minutes. |
| `maxretry` | Nombre de tentatives échouées autorisées avant bannissement : 5. |
| `banaction` | Définit nftables comme mécanisme de bannissement. |
| `enabled` | Active la surveillance du service SSH. |
| `backend` | Utilise systemd pour récupérer les événements du service SSH. |

Le réseau `192.168.32.0/24` est exclu du bannissement afin de préserver l'accès depuis le réseau de gestion du laboratoire.

## 4. Vérifier le fonctionnement du service

Vérifier l'état du service :

```bash
sudo systemctl status fail2ban
```

Afficher les prisons actives :

```bash
sudo fail2ban-client status
```

Consulter l'état de la prison SSH :

```bash
sudo fail2ban-client status sshd
```

Cette dernière commande affiche notamment le nombre de tentatives échouées, les adresses actuellement bannies et le nombre total de bannissements.

## 5. Captures de configuration

La capture suivante présente la configuration de Fail2ban et les paramètres de protection SSH.

![Configuration Fail2ban](screenshot/fail2ban-config.png)

