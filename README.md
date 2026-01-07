# 📊 Projet Zabbix – Infrastructure de Monitoring Centralisée sur AWS

<div align="center">

![Zabbix](https://img.shields.io/badge/Zabbix-7.0-red?style=for-the-badge\&logo=zabbix)
![AWS](https://img.shields.io/badge/AWS-EC2-orange?style=for-the-badge\&logo=amazon-aws)
![Docker](https://img.shields.io/badge/Docker-Compose-blue?style=for-the-badge\&logo=docker)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420?style=for-the-badge\&logo=ubuntu)
![Windows](https://img.shields.io/badge/Windows-Server-0078D6?style=for-the-badge\&logo=windows)

**Mise en œuvre d'une infrastructure de monitoring centralisée sur AWS avec Zabbix conteneurisé pour surveiller un parc hybride (Linux & Windows)**

</div>

## 👩‍🎓 Informations

* **Étudiante** : Soukaina LAKBICHI
* **Filière** : Big Data & Cloud Computing
* **Année universitaire** : 2025 – 2026
* **Encadrant** : Prof. Azeddine KHIAT


## 📝 Description du Projet

Ce projet consiste à concevoir et déployer une **infrastructure de supervision centralisée sur AWS** afin de surveiller un parc informatique hybride composé de **machines Linux et Windows**.
La solution repose sur **Zabbix**, déployé sous forme de **conteneurs Docker**, et des **agents Zabbix** installés sur chaque machine cliente.

L’objectif est d’assurer :

* La **collecte des métriques système** (CPU, RAM, disque, réseau),
* La **visualisation en temps réel** via des tableaux de bord,
* La **détection des anomalies** grâce aux alertes.

## 🎯 Objectifs

### Objectifs pédagogiques

* Comprendre l’architecture **Cloud AWS**
* Mettre en œuvre un **VPC, Subnet et Security Groups**
* Déployer une application via **Docker & Docker Compose**
* Superviser un environnement **Linux & Windows**

### Objectifs techniques

* Déployer un serveur **Zabbix conteneurisé**
* Installer et configurer les **agents Zabbix**
* Mettre en place des **tableaux de bord de monitoring**
* Visualiser les **données en temps réel**

## 🧱 Architecture globale

L’architecture repose sur un **VPC AWS** contenant trois instances EC2 :

| Instance       | OS             | Type      | Rôle                   |
| -------------- | -------------- | --------- | ---------------------- |
| Zabbix-Server  | Ubuntu 22.04   | t3.large  | Serveur de supervision |
| Linux-Client   | Ubuntu 22.04   | t3.medium | Machine supervisée     |
| Windows-Client | Windows Server | t3.large  | Machine supervisée     |

Les agents Zabbix installés sur les clients communiquent avec le serveur via :

* **10050** (Agent)
* **10051** (Serveur)

L’interface Web Zabbix est accessible via :

* **80 / 443**

L’accès aux machines est assuré par :

* **SSH (22)** pour Linux
* **RDP (3389)** pour Windows

📸 *Schéma de l’architecture*


![img.png](screens/architecture.png)



## 🌐 Infrastructure AWS

### Réseau

* VPC
* Subnet public
* Internet Gateway
* Route Table
* Security Groups

### VPC
![img.png](screens/vpc.png)

### Subnet
![img.png](screens/subnet.png)

### Security Group
![img.png](screens/security-groups.png)


## 🖥️ Instances EC2


![img.png](screens/ec2-running.png)

## 🐳 Déploiement du serveur Zabbix

### Installation Docker

```bash
sudo apt update
sudo apt install docker.io docker-compose -y
sudo systemctl enable docker
sudo systemctl start docker
```


![img.png](screens/docker-install.png)


### Docker Compose

Zabbix est lancé avec :

* Zabbix Server
* Zabbix Web
* Base de données

![img.png](screens/containers-running.png)



### Interface Zabbix

Accès via :

```
http://<IP_PUBLIQUE_ZABBIX>
```
### Zabbix Login
![img.png](screens/zabbix-login.png)

### Zabbix Dashboard
![img.png](screens/zabbix-dashboard.png)


## 🖥️ Configuration des agents

### Linux Client

* Installation de l’agent
* Configuration du serveur Zabbix
* Démarrage du service



![img.png](screens/Linux-agent-running.png)


### Windows Client

* Installation de Zabbix Agent
* Configuration
* Ouverture du port 10050
* Démarrage du service



![img.png](screens/windows-agent.png)


## 📊 Monitoring

### Ajout des hôtes


![img.png](screens/hosts.png)


### Statut ZBX vert



![img.png](screens/zbx-green.png)


### Données temps réel


![img.png](screens/latest-data.png)

## 🏁 Conclusion

Ce projet a permis de déployer une **solution complète de monitoring cloud** basée sur **AWS, Docker et Zabbix**.
La supervision d’un environnement hybride Linux & Windows a été mise en place avec succès, permettant une **visualisation en temps réel**, une **centralisation des données** et une **gestion efficace des performances système**.

Cette architecture constitue une base solide pour des environnements professionnels nécessitant une **supervision fiable, sécurisée et évolutive**.

