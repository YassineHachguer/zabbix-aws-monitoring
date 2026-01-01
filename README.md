# Projet Zabbix - Infrastructure de Monitoring Centralisée sur AWS

<div align="center">

![Zabbix](https://img.shields.io/badge/Zabbix-7.0-red?style=for-the-badge&logo=zabbix)
![AWS](https://img.shields.io/badge/AWS-EC2-orange?style=for-the-badge&logo=amazon-aws)
![Docker](https://img.shields.io/badge/Docker-Compose-blue?style=for-the-badge&logo=docker)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?style=for-the-badge&logo=ubuntu)
![Windows](https://img.shields.io/badge/Windows-Server_2025-0078D6?style=for-the-badge&logo=windows)

**Mise en œuvre d'une infrastructure de monitoring centralisée sur AWS avec Zabbix conteneurisé pour surveiller un parc hybride (Linux & Windows)**



</div>

---


## Description du Projet

Ce projet consiste en la **mise en œuvre d'une infrastructure de monitoring centralisée sur AWS** utilisant **Zabbix** dans un environnement conteneurisé (Docker) pour superviser un parc informatique hybride composé de serveurs **Linux** et **Windows**.

L'infrastructure déployée permet une surveillance en temps réel des ressources système (CPU, RAM, disque, réseau), la génération d'alertes automatiques et la visualisation de métriques de performance via des tableaux de bord intuitifs.

### Points Clés

-  Déploiement complet sur **AWS Cloud** (VPC, EC2, Security Groups)
-  Architecture **conteneurisée** avec Docker & Docker Compose
-  Monitoring **temps réel** multi-OS (Linux & Windows)
-  Système d'**alertes automatiques** configurables
-  **Tableaux de bord** et graphiques de performance
-  Infrastructure **sécurisée** avec isolation réseau

---

##  Objectifs

### Objectifs Pédagogiques

 Maîtriser le déploiement d'infrastructure sur **AWS Cloud**  
 Comprendre l'architecture **VPC** et la segmentation réseau  
 Implémenter une solution de **monitoring centralisée** professionnelle  
 Utiliser **Docker** pour la conteneurisation d'applications  
 Configurer la supervision d'un parc **hybride** (Linux/Windows)  
 Automatiser le déploiement avec **Infrastructure as Code**  

### Objectifs Techniques

 Déployer un serveur Zabbix haute disponibilité  
 Configurer des agents de monitoring sur différents OS  
 Mettre en place des métriques de performance pertinentes  
 Créer des alertes intelligentes basées sur des seuils  
 Générer des rapports de performance automatisés  

---

##  Architecture Technique

### Schéma d'Architecture

![img.png](screens/img.png)

### Infrastructure AWS

#### Réseau

| Composant | Détail | CIDR/ID |
|-----------|--------|---------|
| **VPC** | Virtual Private Cloud | `10.0.0.0/16` |
| **Subnet** | Sous-réseau public | `10.0.1.0/24` |
| **Internet Gateway** | Accès Internet | Attaché au VPC |
| **Route Table** | Table de routage publique | Route 0.0.0.0/0 → IGW |

#### Instances EC2

| Instance | Type | OS | vCPU | RAM | Stockage | IP Privée | Rôle |
|----------|------|----|----|-----|----------|-----------|------|
| **Zabbix Server** | t3.large | Ubuntu 22.04 LTS | 2 | 8 GB | 20 GB gp3 | 10.0.1.134 | Serveur de monitoring |
| **Linux Client** | t3.medium | Ubuntu 22.04 LTS | 2 | 4 GB | 10 GB gp3 | 10.0.1.100 | Agent Linux |
| **Windows Client** | t3.large | Windows Server 2022 | 2 | 8 GB | 30 GB gp3 | 10.0.1.x | Agent Windows |

#### Security Groups

**SG-Zabbix-Server :**
```
Inbound:
  - SSH (22) : 0.0.0.0/0
  - HTTP (80) : 0.0.0.0/0
  - HTTPS (443) : 0.0.0.0/0
  - Zabbix Server (10051) : 10.0.0.0/16
  - Zabbix Agent (10050) : 10.0.0.0/16
Outbound: All traffic
```

**SG-Linux-Client :**
```
Inbound:
  - SSH (22) : 0.0.0.0/0
  - Zabbix Agent (10050) : SG-Zabbix-Server
Outbound: All traffic
```

**SG-Windows-Client :**
```
Inbound:
  - RDP (3389) : 0.0.0.0/0
  - Zabbix Agent (10050) : SG-Zabbix-Server
Outbound: All traffic
```

---

## Technologies Utilisées

### Cloud & Infrastructure

| Technologie | Version | Usage |
|-------------|---------|-------|
| ![AWS](https://img.shields.io/badge/AWS-EC2-orange?logo=amazon-aws) | N/A | Infrastructure Cloud |
| ![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420?logo=ubuntu) | 22.04 LTS | Système d'exploitation serveur |
| ![Windows](https://img.shields.io/badge/Windows-Server_2022-0078D6?logo=windows) | 2022 | Système d'exploitation client |

### Conteneurisation & Orchestration

| Technologie | Version | Usage |
|-------------|---------|-------|
| ![Docker](https://img.shields.io/badge/Docker-24.x-blue?logo=docker) | 24.x | Conteneurisation |
| ![Docker Compose](https://img.shields.io/badge/Docker_Compose-2.x-blue?logo=docker) | 2.x | Orchestration multi-conteneurs |

### Monitoring & Base de Données

| Technologie | Version | Usage |
|-------------|---------|-------|
| ![Zabbix](https://img.shields.io/badge/Zabbix-7.0-red?logo=zabbix) | 7.0.22 | Solution de monitoring |
| ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue?logo=postgresql) | 15 Alpine | Base de données |
| ![Nginx](https://img.shields.io/badge/Nginx-Alpine-green?logo=nginx) | Alpine | Serveur web |

### Outils de Développement

| Technologie | Version | Usage |
|-------------|---------|-------|
| ![Git](https://img.shields.io/badge/Git-2.x-orange?logo=git) | 2.x | Versioning |
| ![GitHub](https://img.shields.io/badge/GitHub-Repo-black?logo=github) | N/A | Hébergement code source |
| ![Markdown](https://img.shields.io/badge/Markdown-Docs-lightgrey?logo=markdown) | N/A | Documentation |

---

## Prérequis

### Compte AWS

- Compte **AWS Learner Lab** actif
- Budget disponible : **50$**
- Région : **us-east-1** (N. Virginia)

### Connaissances Recommandées

- Notions de base sur **AWS** (EC2, VPC, Security Groups)
- Ligne de commande **Linux** (bash, ssh)
- Concepts de **conteneurisation** (Docker)
- Bases de **réseautage** (TCP/IP, ports)

### Outils Locaux

- Terminal SSH (PuTTY, OpenSSH, ou terminal intégré)
- Navigateur web moderne (Chrome, Firefox)
- Éditeur de texte (VS Code, Notepad++, nano)

---

## Guide d'Installation Rapide

### Installation Rapide

```bash
# 1. Cloner le dépôt
git clone https://github.com/YassineHachguer/zabbix-aws-monitoring.git
cd zabbix-aws-monitoring

# 2. Déployer le serveur Zabbix (sur l'instance Zabbix Server)
ssh -i votre-cle.pem ubuntu@<IP-ZABBIX-SERVER>
cd zabbix-aws-monitoring
docker-compose up -d

# 3. Installer l'agent Linux (sur l'instance Linux Client)
ssh -i votre-cle.pem ubuntu@<IP-LINUX-CLIENT>
./scripts/install_agent_linux.sh

# 4. Installer l'agent Windows (sur l'instance Windows Client)
# Télécharger et exécuter scripts/install_agent_windows.ps1

# 5. Accéder à Zabbix
# URL: http://<IP-PUBLIQUE-ZABBIX-SERVER>
# Username: Admin
# Password: zabbix
```

---

## Installation Détaillée

### Phase 1️ : Configuration AWS

#### Étape 1 : Création du VPC

```bash
VPC ID: vpc-xxxxxxxx
CIDR: 10.0.0.0/16
```

#### Étape 2 : Création du Subnet

```bash
Console AWS > VPC > Subnets > Create subnet

Paramètres:
- VPC: vpc-xxxxxx
- Subnet name: Subnet-Zabbix-Public
- Availability Zone: us-east-1a
- IPv4 CIDR: 10.0.1.0/24
```

#### Étape 3 : Configuration Internet Gateway

```bash
VPC > Internet Gateways > Create internet gateway
- Name: IGW-Zabbix
- Attach to VPC: vpc-xxxxxxxxx
```

#### Étape 4 : Table de Routage

```bash
VPC > Route Tables > Create route table
- Name: RT-Zabbix-Public
- VPC: vpc-xxxxxxxx
- Add route: 0.0.0.0/0 → Internet Gateway
- Associate subnet: Subnet-Zabbix-Public
```

#### Étape 5 : Security Groups

Voir les détails dans la section [Architecture Technique](#️-architecture-technique)

#### Étape 6 : Lancement des Instances EC2

**Serveur Zabbix :**
```bash
EC2 > Launch Instance
- Name: Zabbix-Server
- AMI: Ubuntu Server 22.04 LTS
- Instance type: t3.large
- Key pair: Créer/Sélectionner
- Network: vpc-xxxxxxxxx
- Subnet: Subnet-Zabbix-Public
- Security group: SG-Zabbix-Server
- Storage: 20 GB gp3
```

**Clients Linux & Windows :** Suivre le même processus avec les configurations respectives.

---

### Phase 2️ : Déploiement Zabbix Server

#### Étape 1 : Connexion SSH

```bash
chmod 400 votre-cle.pem
ssh -i votre-cle.pem ubuntu@<IP-PUBLIQUE-ZABBIX-SERVER>
```

#### Étape 2 : Installation Docker

```bash
# Mise à jour du système
sudo apt update && sudo apt upgrade -y

# Installation Docker
sudo apt install -y docker.io docker-compose

# Démarrer Docker
sudo systemctl start docker
sudo systemctl enable docker

# Ajouter l'utilisateur au groupe docker
sudo usermod -aG docker ubuntu
newgrp docker

# Vérification
docker --version
docker-compose --version
```

#### Étape 3 : Configuration Docker Compose

```bash
# Créer le répertoire de travail
mkdir ~/zabbix-docker
cd ~/zabbix-docker

# Créer le fichier docker-compose.yml
nano docker-compose.yml
```


#### Étape 4 : Lancement des Conteneurs

```bash
# Démarrer Zabbix
docker-compose up -d

# Vérifier l'état des conteneurs
docker-compose ps

# Consulter les logs
docker-compose logs -f
```

**Attendre 2-3 minutes** que tous les services démarrent.

#### Étape 5 : Accès à l'Interface Web

```bash
URL: http://<IP-PUBLIQUE-ZABBIX-SERVER>

Identifiants par défaut:
- Username: Admin
- Password: zabbix
```

---

### Phase 3️ : Configuration des Agents

####  Agent Linux (Zabbix Agent 2)

**Installation :**

```bash
# Connexion SSH au client Linux
ssh -i votre-cle.pem ubuntu@<IP-PUBLIQUE-LINUX-CLIENT>

# Installation du dépôt Zabbix
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_7.0-2+ubuntu22.04_all.deb
sudo dpkg -i zabbix-release_7.0-2+ubuntu22.04_all.deb
sudo apt update

# Installation de l'agent
sudo apt install -y zabbix-agent2
```

**Configuration :**

```bash
# Éditer la configuration
sudo nano /etc/zabbix/zabbix_agent2.conf

# Modifier ces lignes:
Server=10.0.1.x
ServerActive=10.0.1.x
Hostname=Linux-Client
```

**Démarrage :**

```bash
# Redémarrer l'agent
sudo systemctl restart zabbix-agent2
sudo systemctl enable zabbix-agent2

# Vérifier le statut
sudo systemctl status zabbix-agent2

# Vérifier que le port écoute
sudo ss -tulpn | grep 10050
```

#### Agent Windows

**Installation :**

1. Se connecter en RDP à l'instance Windows
2. Télécharger l'agent depuis : https://www.zabbix.com/download_agents
3. Installer le fichier MSI

**Configuration :**

```powershell
# Éditer le fichier de configuration
notepad "C:\Program Files\Zabbix Agent\zabbix_agentd.conf"

# Modifier:
Server=10.0.1.x
ServerActive=10.0.1.x
Hostname=Windows-Client
```

**Configuration du Pare-feu :**

```powershell
# PowerShell en Administrateur
New-NetFirewallRule -DisplayName "Zabbix Agent" -Direction Inbound -Protocol TCP -LocalPort 10050 -Action Allow
```

**Redémarrage du Service :**

```powershell
Restart-Service "Zabbix Agent"
Get-Service "Zabbix Agent"
```

---

## Configuration du Monitoring

### Ajout des Hôtes dans Zabbix

#### Configuration du Client Linux

```bash
Interface Zabbix: Configuration > Hosts > Create host

Onglet "Host":
- Host name: Linux-Client
- Groups: Linux servers
- Interfaces: Agent
  - IP: 10.0.1.x
  - Port: 10050

Onglet "Templates":
- Link new templates: "Linux by Zabbix agent active"

[Add]
```

#### Configuration du Client Windows

```bash
Configuration > Hosts > Create host

Onglet "Host":
- Host name: Windows-Client
- Groups: Windows servers
- Interfaces: Agent
  - IP: 10.0.1.x
  - Port: 10050

Onglet "Templates":
- Link new templates: "Windows by Zabbix agent"

[Add]
```

### Vérification de la Connexion

```bash
Configuration > Hosts

Vérifier la colonne "Availability":
✅ ZBX en VERT = Connexion établie
❌ ZBX en ROUGE = Problème de connexion
```

---

## Fonctionnalités Implémentées

### Monitoring Temps Réel

#### Métriques Linux
-  **CPU** : Utilisation, load average, contexte switching
-  **Mémoire** : RAM totale, utilisée, libre, cache, swap
-  **Disque** : Espace utilisé, IOPS, latence
-  **Réseau** : Trafic entrant/sortant, paquets, erreurs
-  **Processus** : Nombre, états, threads
-  **Services** : État des services système

#### Métriques Windows
-  **CPU** : Utilisation par cœur, temps processeur
-  **Mémoire** : RAM physique, virtuelle, pagefile
-  **Disque** : Espace, performance, fragmentation
-  **Réseau** : Interfaces, bande passante, connexions
-  **Services Windows** : État, démarrage automatique
-  **EventLog** : Erreurs système et applications

### Système d'Alertes

#### Alertes Configurées
- 🔴 **Critique** : CPU > 90%, RAM > 95%, Disque > 95%
- 🟠 **Warning** : CPU > 75%, RAM > 85%, Disque > 85%
- 🟡 **Info** : Redémarrage système, service arrêté


### 📈 Tableaux de Bord & Rapports

#### Dashboards Personnalisés
- Vue d'ensemble globale (tous les hosts)
- Dashboard par serveur (détails individuels)
-  Performance réseau
- Utilisation stockage

#### Graphiques Disponibles
- CPU utilization (temps réel, historique)
- Memory usage (distribution, évolution)
- Disk I/O (lecture/écriture)
- Network traffic (in/out)
- Custom metrics (configurables)


---

## 📸 Captures d'Écran

### 🎨 Interface Zabbix

#### 1. Dashboard Principal
![img.png](screens/img_1.png)
*Vue d'ensemble du monitoring avec statut de tous les hosts*

#### 2. Liste des Hosts
![img.png](screens/img_2.png)
*Configuration des hosts avec indicateurs ZBX verts*

#### 3. Latest Data - Métriques Temps Réel
![img.png](screens/img_3.png)
*Données en temps réel : CPU, RAM, Disque, Réseau*

#### 4. Graphiques de Performance
![img.png](screens/img_4.png)


#### 5. Alertes et Problèmes
![img.png](screens/img_5.png)
*Liste des alertes actives et historique*

