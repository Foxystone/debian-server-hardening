# debian-server-hardening

# Debian Server – Linux Homelab & Security

## Présentation

Ce projet consiste à déployer et sécuriser un serveur Linux Debian dans une machine virtuelle VirtualBox.

## Environnement technique

| Composant | Configuration |
|---|---|
| Système | Debian GNU/Linux 13 (Trixie) |
| Virtualisation | Oracle VirtualBox |
| Mémoire vive | 4 Go |
| Processeurs virtuels | 2 vCPU |
| Stockage | 32 Go |
| Réseau | NAT |
| Nom d'hôte | debian-server |
| Accès distant | OpenSSH |
| Pare-feu | UFW |

## 1. Installation de Debian

Installation minimale de Debian 13, sans environnement graphique, afin de disposer d'un serveur léger administrable en ligne de commande.

Configuration effectuée :
- Partitionnement assisté sur le disque virtuel.
- Création d'un utilisateur standard : `rayan`.
- Installation du serveur SSH.
- Installation des utilitaires système usuels.

## 2. Installation des outils

Installation des paquets nécessaires à l'administration du serveur :

```bash
sudo apt install sudo openssh-server ufw curl wget git nano -y
```

| Paquet | Fonction |
|---|---|
| sudo | Exécution de commandes avec privilèges administrateur |
| openssh-server | Accès distant sécurisé |
| ufw | Gestion simplifiée du pare-feu |
| curl / wget | Téléchargement et tests réseau |
| git | Gestion de versions |
| nano | Édition de fichiers |

Mise à jour des dépôts :

```bash
sudo apt update
```

## 3. Configuration SSH

Vérification du service SSH :

```bash
sudo systemctl status ssh
```

Activation du démarrage automatique :

```bash
sudo systemctl enable ssh
```

Vérification de l'état du service :

```bash
sudo systemctl is-enabled ssh
sudo systemctl is-active ssh
```

Le serveur SSH écoute sur le port TCP 22.

Vérification :

```bash
sudo ss -tlnp | grep :22
```

## 4. Configuration réseau VirtualBox

La machine virtuelle utilise le mode réseau NAT.

Une redirection de port a été configurée afin de permettre à Windows de communiquer avec le serveur Debian.

| Paramètre | Valeur |
|---|---|
| Protocole | TCP |
| IP hôte | 127.0.0.1 |
| Port hôte | 2222 |
| IP invitée | 10.0.2.15 |
| Port invité | 22 |

Connexion depuis Windows PowerShell :

```powershell
ssh rayan@127.0.0.1 -p 2222
```

Test du port depuis Windows :

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

## 5. Configuration du pare-feu UFW

Installation de UFW :

```bash
sudo apt install ufw -y
```

Autorisation du trafic SSH :

```bash
sudo ufw allow 22/tcp
```

Configuration des politiques par défaut :

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Activation du pare-feu :

```bash
sudo ufw enable
```

Vérification :

```bash
sudo ufw status verbose
```

Politique de sécurité mise en place :
- Refus des connexions entrantes par défaut.
- Autorisation des connexions sortantes.
- Autorisation explicite du trafic SSH sur le port TCP 22.
- Transfert de trafic désactivé.

## 6. État actuel du projet

- [x] Installation de Debian 13.
- [x] Installation des outils d'administration.
- [x] Installation et activation de SSH.
- [x] Configuration de la redirection de port VirtualBox.
- [x] Connexion SSH depuis Windows.
- [x] Installation et activation du pare-feu UFW.
- [x] Autorisation du trafic SSH dans le pare-feu.

## 7. Améliorations prévues

Les prochaines étapes du projet seront :
- Renforcement de la configuration SSH.
- Désactivation de l'authentification par mot de passe au profit des clés SSH.
- Mise en place d'une gestion plus stricte des utilisateurs et permissions.
- Analyse des journaux système et des tentatives de connexion.
- Réalisation de tests de sécurité.
- Documentation des résultats et des mesures correctives.

## Objectifs pédagogiques

Ce projet permet de développer des compétences pratiques en :
- Administration système Linux.
- Gestion des services et des processus.
- Administration réseau.
- Configuration d'un pare-feu.
- Sécurisation des accès distants.
- Utilisation de SSH et Git.

---
