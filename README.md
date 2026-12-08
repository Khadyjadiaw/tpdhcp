# Compte rendu du TP : Serveur DHCP avec Kea

| | |
|---|---|
| **Établissement** | DGI-ESP / UCAD |
| **Classe** | L3 GLSI |
| **Module** | Services Réseaux Avancés |
| **Année** | 2026-2027 |
| **Professeur** | Dr. Kéba GUEYE |
| **Réalisé par** | Khady Diaw |

> Les captures d'écran se trouvent dans ce dépôt, numérotées dans l'ordre des étapes du TP.

## Sommaire

1. [Introduction](#introduction)
2. [Définitions](#définitions)
3. [Environnement et plan d'adressage](#environnement-et-plan-dadressage)
4. [Étape 1 : installation de Kea, subnet, pool et réservation](#étape-1--installation-de-kea-subnet-pool-et-réservation)
5. [Étape 2 : validation de la syntaxe et redémarrage du service](#étape-2--validation-de-la-syntaxe-et-redémarrage-du-service)
6. [Étape 3 : observation du cycle DORA avec Wireshark](#étape-3--observation-du-cycle-dora-avec-wireshark)
7. [Étape 4 : vérification de la réservation par adresse MAC](#étape-4--vérification-de-la-réservation-par-adresse-mac)
8. [Étape 5 : backend MySQL et API REST](#étape-5--backend-mysql-et-api-rest)
9. [Adaptations et points importants](#adaptations-et-points-importants)
10. [Conclusion](#conclusion)

---

## Introduction

Le **DHCP** (*Dynamic Host Configuration Protocol*) attribue automatiquement aux machines d'un réseau leur configuration IP : adresse, masque, passerelle et serveurs DNS. Sans lui, chaque poste devrait être configuré à la main, avec un risque de doublons d'adresses.

**Kea** est le serveur DHCP moderne développé par l'ISC, qui remplace l'ancien `isc-dhcp-server`. Sa configuration est écrite en **JSON**, il peut stocker ses baux dans une base de données (MySQL, PostgreSQL) et il se pilote par une **API REST**.

Dans ce TP, j'ai installé et configuré Kea, observé l'échange DHCP avec Wireshark, vérifié une réservation par adresse MAC, puis déplacé le stockage des baux vers MySQL et interrogé les baux actifs par l'API REST.

## Définitions

| Terme | Définition |
|---|---|
| **Bail (*lease*)** | Attribution d'une adresse IP à un client pour une durée limitée ; le client doit le renouveler avant son expiration |
| **Subnet** | Le réseau géré par le serveur, défini par une adresse et un masque (ici `192.168.50.0/24`) |
| **Pool** | La plage d'adresses que le serveur peut distribuer dynamiquement |
| **Réservation** | Association fixe entre une machine (identifiée par son adresse MAC) et une adresse IP |
| **Adresse MAC** | Identifiant physique d'une carte réseau, sur 6 octets (ex. `08:00:27:36:1a:61`), en principe unique |
| **Broadcast** | Message envoyé à toutes les machines du réseau local (`255.255.255.255`) ; il ne traverse pas les routeurs |
| **DORA** | Les 4 messages d'une attribution DHCP : **D**iscover, **O**ffer, **R**equest, **A**cknowledge |
| **BOOTP** | Ancien protocole dont DHCP est l'évolution ; DHCP en reprend le format de paquet |
| **Backend** | Système de stockage utilisé par Kea pour ses baux : fichier (`memfile`) ou base de données |
| **Hook** | Bibliothèque chargée par Kea pour ajouter des fonctionnalités (ici `lease_cmds`, les commandes de gestion des baux) |
| **Agent de contrôle** | Service `kea-ctrl-agent`, qui expose l'API REST en HTTP et transmet les commandes au serveur DHCP |
| **API REST** | Interface qui permet de piloter un service en lui envoyant des requêtes HTTP, ici avec un corps en JSON |
| **AppArmor** | Mécanisme de sécurité d'Ubuntu qui limite les fichiers et ressources accessibles à chaque programme |

## Environnement et plan d'adressage

Un serveur DHCP répond à toutes les demandes du réseau. Pour ne pas entrer en conflit avec le serveur DHCP de la box (ce qui créerait un **serveur DHCP pirate**), le TP est réalisé sur un **réseau interne VirtualBox** nommé `dhcpnet`, isolé du reste du réseau.

| Rôle | Machine | Cartes réseau |
|---|---|---|
| Serveur Kea | VM Ubuntu 24.04 | `enp0s3` : accès par pont (Internet) ; `enp0s8` : réseau interne `dhcpnet` |
| Client | VM Debian 13 | `enp0s3` : réseau interne `dhcpnet` uniquement, MAC `08:00:27:36:1a:61` |

| Élément | Valeur |
|---|---|
| Réseau | `192.168.50.0/24` |
| Serveur (IP fixe) | `192.168.50.1` |
| Pool | `192.168.50.100` à `192.168.50.200` |
| Réservation (client Debian) | `192.168.50.50` |
| Passerelle / DNS donnés aux clients | `192.168.50.1` / `8.8.8.8` |
| Durée du bail | 3600 s (1 heure) |

Logiciels : Kea **2.4.1**, MariaDB **10.11** (compatible MySQL), Wireshark **4.2.2**.

---

## Étape 1 : installation de Kea, subnet, pool et réservation

### Installation

```bash
sudo apt update
sudo apt install kea-dhcp4-server kea-ctrl-agent kea-admin wireshark -y
kea-dhcp4 -V
```

| Paquet | Rôle |
|---|---|
| `kea-dhcp4-server` | Serveur DHCP pour IPv4 |
| `kea-ctrl-agent` | Agent de contrôle, qui fournit l'API REST (étape 5) |
| `kea-admin` | Outil d'administration des bases de données de Kea (étape 5) |
| `wireshark` | Analyseur de trafic réseau (étape 3) |

`kea-dhcp4 -V` affiche la version **2.4.1** et les backends disponibles, dont `MySQL backend 19.0`.

### Réseau interne et adresse fixe du serveur

Dans VirtualBox, j'ai ajouté à la VM Ubuntu un **adaptateur 2** en mode « Réseau interne » nommé `dhcpnet`, et placé l'unique adaptateur de la VM Debian sur ce même réseau. La nouvelle carte d'Ubuntu s'appelle `enp0s8`.

Un serveur DHCP doit avoir une **adresse fixe** (il ne peut pas obtenir la sienne par DHCP) :

```bash
sudo nmcli con add type ethernet ifname enp0s8 con-name dhcpnet ipv4.method manual ipv4.addresses 192.168.50.1/24
sudo nmcli con up dhcpnet
ip a show enp0s8
```

- `nmcli con add` crée une connexion NetworkManager pour `enp0s8`, en adressage **manuel** ;
- `nmcli con up` l'active ;
- `ip a show enp0s8` confirme l'adresse `192.168.50.1/24`.

### Configuration du subnet, du pool et de la réservation

Le fichier d'origine, très long, est sauvegardé, puis remplacé par une configuration minimale :

```bash
sudo mv /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.orig
sudo nano /etc/kea/kea-dhcp4.conf
```

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "enp0s8" ]
    },
    "lease-database": {
      "type": "memfile"
    },
    "valid-lifetime": 3600,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.50.0/24",
        "pools": [ { "pool": "192.168.50.100 - 192.168.50.200" } ],
        "option-data": [
          { "name": "routers", "data": "192.168.50.1" },
          { "name": "domain-name-servers", "data": "8.8.8.8" }
        ],
        "reservations": [
          {
            "hw-address": "08:00:27:36:1a:61",
            "ip-address": "192.168.50.50",
            "hostname": "debian-client"
          }
        ]
      }
    ]
  }
}
```

| Élément | Rôle |
|---|---|
| `interfaces` | Kea n'écoute que sur `enp0s8`, jamais sur le réseau de la box |
| `lease-database` → `memfile` | Les baux sont d'abord stockés dans un fichier (remplacé par MySQL à l'étape 5) |
| `valid-lifetime` | Durée du bail : 3600 secondes |
| `subnet` | Le réseau géré |
| `pools` | La plage d'adresses distribuées dynamiquement |
| `option-data` | Les options envoyées aux clients : passerelle (`routers`) et DNS (`domain-name-servers`) |
| `reservations` | La réservation : la MAC du client Debian reçoit toujours `192.168.50.50` |

L'adresse réservée (`.50`) est volontairement **hors du pool** (`.100` à `.200`), pour qu'elle ne puisse jamais être donnée à une autre machine.

---

## Étape 2 : validation de la syntaxe et redémarrage du service

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

L'option `-t` (*test*) lit et vérifie la configuration **sans démarrer** le serveur. Une erreur dans le fichier empêcherait le service de démarrer et priverait tous les clients d'adresse : on valide donc toujours avant de redémarrer. Le résultat ne contient aucune ligne `ERROR` et confirme `a new subnet has been added to configuration: 192.168.50.0/24` et `listening on interface enp0s8`. Les lignes `WARN` concernent le multi-threading et ne sont pas des erreurs.

```bash
sudo systemctl restart kea-dhcp4-server
sudo systemctl status kea-dhcp4-server
sudo ss -ulnp | grep 67
```

- le service est `active (running)` et `enabled` (démarrage automatique au boot) ;
- `ss -ulnp` montre `kea-dhcp4` en écoute sur `192.168.50.1:67` (UDP). L'état `UNCONN` est normal pour UDP, qui n'établit pas de connexion.

---

## Étape 3 : observation du cycle DORA avec Wireshark

```bash
sudo usermod -aG wireshark $USER
newgrp wireshark
wireshark &
```

- `usermod -aG wireshark` ajoute mon compte au groupe autorisé à capturer le trafic ;
- `newgrp wireshark` active ce groupe dans le terminal courant ;
- `wireshark &` lance Wireshark en arrière-plan.

J'ai lancé la capture sur `enp0s8` avec le filtre **`bootp`** (Wireshark l'accepte encore, mais le nom actuel du filtre est `dhcp`), puis démarré le client Debian, qui demande automatiquement une adresse.

| N° | Message | Source → Destination | Rôle |
|---|---|---|---|
| 8 | **Discover** | `0.0.0.0` → `255.255.255.255` | Le client, sans adresse, cherche un serveur DHCP en broadcast |
| 9 | **Offer** | `192.168.50.1` → `192.168.50.50` | Kea propose l'adresse réservée |
| 10 | **Request** | `0.0.0.0` → `255.255.255.255` | Le client demande officiellement cette adresse, en broadcast pour informer tous les serveurs de son choix |
| 11 | **ACK** | `192.168.50.1` → `192.168.50.50` | Kea confirme l'attribution pour la durée du bail |

Le détail des paquets montre la MAC du client (`08:00:27:36:1a:61`) et les ports UDP utilisés : **68** côté client, **67** côté serveur.

---

## Étape 4 : vérification de la réservation par adresse MAC

### Attribution initiale

Sur Debian, `ip a` montre `inet 192.168.50.50/24 … dynamic` : l'adresse réservée a bien été obtenue par DHCP, avec un bail de 3600 s.

### Renouvellements successifs

```bash
sudo ifdown enp0s3
sudo ifup enp0s3
ip a show enp0s3
```

`ifdown` libère l'adresse, `ifup` relance une demande DHCP. Le client `dhcpcd` affiche le déroulement : `offered 192.168.50.50 from 192.168.50.1`, puis `leased 192.168.50.50 for 3600 seconds` et `adding default route via 192.168.50.1`. Répétée plusieurs fois, l'opération donne **toujours** `192.168.50.50`.

### Contre-épreuve : changement de MAC

Pour prouver que l'adresse dépend de la MAC, j'ai généré une nouvelle MAC pour Debian dans VirtualBox (`08:00:27:53:d6:9e`) :

| MAC du client | Adresse reçue | Origine |
|---|---|---|
| `08:00:27:36:1a:61` (réservée) | `192.168.50.50` | Réservation |
| `08:00:27:53:d6:9e` (nouvelle) | `192.168.50.100` | Première adresse du pool |
| `08:00:27:36:1a:61` (remise) | `192.168.50.50` | Réservation |

La réservation s'applique donc uniquement à la machine dont la MAC est déclarée, et de façon systématique.

---

## Étape 5 : backend MySQL et API REST

### Création de la base

```bash
sudo mysql
```

```sql
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'passer123';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

La base `kea` et l'utilisateur `kea` sont créés. L'utilisateur n'a de droits que sur cette base (principe du **moindre privilège**).

### Initialisation du schéma

```bash
sudo kea-admin db-init mysql -u kea -p passer123 -n kea
sudo kea-admin db-version mysql -u kea -p passer123 -n kea
```

`db-init` crée les tables de Kea (dont `lease4`, la table des baux IPv4) ; `db-version` renvoie **19.0**, la version de schéma attendue par Kea 2.4.1.

### Bascule de la configuration

Le bloc `lease-database` est remplacé, et deux blocs sont ajoutés pour l'API :

```json
    "lease-database": {
      "type": "mysql",
      "name": "kea",
      "user": "kea",
      "password": "passer123",
      "host": "127.0.0.1"
    },
    "control-socket": {
      "socket-type": "unix",
      "socket-name": "/run/kea/kea4-ctrl-socket"
    },
    "hooks-libraries": [
      { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" }
    ],
```

| Bloc | Rôle |
|---|---|
| `lease-database` | Les baux sont stockés dans MySQL |
| `control-socket` | Socket par lequel l'agent de contrôle transmet les commandes au serveur DHCP (chemin vérifié dans `/etc/kea/kea-ctrl-agent.conf`) |
| `hooks-libraries` | Charge le hook `lease_cmds`, qui fournit la commande `lease4-get-all` |

> **Point important : `127.0.0.1` au lieu de `localhost`.** Avec `"host": "localhost"`, Kea se connecte à MariaDB par le fichier socket `/var/run/mysqld/mysqld.sock`. Le démarrage échouait avec `Can't connect to local MySQL server through socket … (13)` : le code 13 signifie « permission refusée », car le profil **AppArmor** de Kea ne l'autorise pas à accéder à ce socket. Avec `127.0.0.1`, la connexion passe par TCP, ce qui est autorisé.

Après redémarrage, le service est `active (running)`. Le client Debian renouvelle son bail (`ifdown` / `ifup`), et le bail apparaît dans la base :

```bash
sudo mysql -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, valid_lifetime, expire, hostname FROM kea.lease4;"
```

| ip | mac | valid_lifetime | expire | hostname |
|---|---|---|---|---|
| 192.168.50.50 | 080027361A61 | 3600 | 2026-12-08 23:21:10 | debian-client |

Kea stocke l'adresse IP sous forme de nombre et la MAC en binaire : `INET_NTOA` et `HEX` les rendent lisibles.

### Agent de contrôle

```bash
sudo systemctl status kea-ctrl-agent
```

> **Point important : le mot de passe de l'API.** Depuis cette version, l'agent exige une authentification et ne démarre pas tant que le fichier `/etc/kea/kea-api-password` n'existe pas (`start condition unmet`). Je l'ai créé et protégé :
>
> ```bash
> echo -n "passer123" | sudo tee /etc/kea/kea-api-password
> sudo chown root:_kea /etc/kea/kea-api-password
> sudo chmod 640 /etc/kea/kea-api-password
> sudo systemctl reset-failed kea-ctrl-agent
> sudo systemctl restart kea-ctrl-agent
> ```
>
> Le groupe `_kea` (compte sous lequel tourne l'agent) doit pouvoir lire le fichier ; les autres utilisateurs n'y ont aucun accès.

L'agent est alors `active (running)` et son service HTTP écoute sur le port **8000**.

### Interrogation des baux actifs : `lease4-get-all`

```bash
sudo apt install curl -y
curl -s -u kea-api:passer123 -X POST -H "Content-Type: application/json" \
  -d '{ "command": "lease4-get-all", "service": [ "dhcp4" ] }' \
  http://127.0.0.1:8000/ | python3 -m json.tool
```

| Élément | Rôle |
|---|---|
| `-u kea-api:passer123` | Authentification auprès de l'API |
| `-X POST` | Envoi d'une commande |
| `-H "Content-Type: application/json"` | Le corps de la requête est en JSON |
| `-d '{ … }'` | La commande `lease4-get-all`, destinée au service `dhcp4` |
| `python3 -m json.tool` | Mise en forme de la réponse |

Réponse : `"result": 0` (succès) et `"text": "1 IPv4 lease(s) found."`, avec le bail :

| Champ | Valeur |
|---|---|
| `ip-address` | `192.168.50.50` |
| `hw-address` | `08:00:27:36:1a:61` |
| `hostname` | `debian-client` |
| `subnet-id` | `1` |
| `valid-lft` | `3600` |
| `state` | `0` (bail actif) |

Le chemin de la requête est : `curl` → API HTTP de l'agent de contrôle (port 8000) → socket `/run/kea/kea4-ctrl-socket` → serveur `kea-dhcp4` → hook `lease_cmds` → base MySQL. Les données renvoyées sont identiques à celles de la requête SQL.

---

## Adaptations et points importants

| Point | Explication |
|---|---|
| Réseau interne `dhcpnet` | Évite de créer un serveur DHCP pirate sur le réseau de la box |
| Filtre `bootp` | Accepté mais obsolète dans Wireshark 4 ; le nom actuel est `dhcp` |
| MariaDB à la place de MySQL | Entièrement compatible avec le backend MySQL de Kea |
| `"host": "127.0.0.1"` | AppArmor empêche Kea d'utiliser le socket local de MariaDB |
| Fichier `kea-api-password` | Obligatoire pour que l'agent de contrôle (API REST) démarre |

## Conclusion

Ce TP m'a permis de mettre en place un serveur DHCP complet avec Kea : définition d'un subnet, d'un pool et d'une réservation par adresse MAC, avec une validation systématique de la configuration avant redémarrage. La capture Wireshark rend concret le cycle **DORA**, et la contre-épreuve sur l'adresse MAC montre comment Kea distingue adresses réservées et dynamiques.

La dernière étape illustre l'intérêt de Kea en production : les baux sont stockés dans une base de données, consultable en SQL, et le serveur se pilote par une API REST authentifiée, ce qui permet de l'intégrer à des outils de supervision ou d'automatisation.
