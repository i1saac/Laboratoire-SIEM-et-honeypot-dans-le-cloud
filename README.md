
🛡️ Déploiement d’une infrastructure de détection et de supervision de sécurité basée sur un Honeypot et un SIEM

**Projet de fin d’année (PFA) — Réseaux et Cybersécurité**

## 📖 Description générale

Ce projet porte sur la conception et le déploiement d’un environnement de cybersécurité virtualisé associant un honeypot à une solution SIEM (*Security Information and Event Management*).

L’approche adoptée consiste à mettre en place un service leurre dans une zone réseau contrôlée afin d’observer les tentatives d’intrusion, d’enregistrer les interactions suspectes et de centraliser les événements générés par les différents équipements et systèmes de sécurité.

L’infrastructure s’appuie sur plusieurs technologies open source, notamment **pfSense, Suricata, Cowrie et Wazuh**, permettant d’explorer les mécanismes de filtrage, de détection, de collecte, d’analyse et de supervision des événements de sécurité.

Ce travail a été réalisé et soutenu dans le cadre de mon projet de fin d’année en réseaux et cybersécurité.

🏰 Ce projet s'inscrit également dans le cadre de la validation des salles 05 (**Honeypot**) et 06 (**SOC : Wazuh + Suricata**) du [Donjon-100](https://github.com/ChristianTsague/Donjon-100).

## 🎯 Objectifs du projet

La mise en place de cette infrastructure vise principalement à :

- Concevoir un réseau virtualisé organisé en plusieurs zones de sécurité.
- Déployer un service leurre permettant d'observer les tentatives d'accès non autorisées.
- Centraliser les journaux générés par les différents systèmes surveillés.
- Identifier les activités suspectes à partir des événements réseau et système.
- Exploiter les mécanismes de détection et les règles de sécurité disponibles.
- Améliorer la visibilité sur les incidents affectant l'infrastructure.
- Étudier l'interopérabilité de plusieurs solutions open source de cybersécurité.

## 🏗️ Conception de l'infrastructure

L'architecture repose sur un ensemble de machines virtuelles déployées sous **VMware**. Chaque composant assure une fonction spécifique dans la chaîne de sécurité.

| Technologie | Rôle dans l'infrastructure |
|---|---|
| **VMware** | Virtualisation et hébergement des machines du laboratoire |
| **pfSense** | Segmentation du réseau et contrôle des communications |
| **Suricata** | Surveillance du trafic et détection des activités suspectes |
| **Cowrie** | Simulation de services SSH et Telnet pour observer les tentatives d'intrusion |
| **Wazuh Manager** | Réception, traitement et analyse des événements de sécurité |
| **Wazuh Indexer** | Indexation et stockage des événements collectés |
| **Wazuh Dashboard** | Consultation des alertes et visualisation des données de sécurité |
| **Ubuntu Server** | Hébergement des composants de supervision |
| **Windows Server / Active Directory** | Environnement Windows et gestion des identités |
| **Kali Linux** | Réalisation des tests de sécurité dans le laboratoire |

La segmentation du réseau permet d'isoler les différents environnements et de maîtriser les communications entre les zones.

## ⚙️ Principales réalisations

### 1. Mise en place d'un service leurre avec Cowrie

Le honeypot Cowrie a été installé dans la zone démilitarisée (**DMZ**) afin de simuler des services SSH et Telnet.

Son déploiement permet d'observer les tentatives de connexion et les interactions effectuées avec les services exposés dans l'environnement de test.

### 2. Centralisation des événements avec Wazuh

Une plateforme Wazuh a été mise en place pour collecter et analyser les journaux de sécurité.

Des agents ont notamment été intégrés aux systèmes Linux et Windows afin de remonter les événements vers la plateforme de supervision.

### 3. Détection des activités réseau avec Suricata

Suricata a été intégré à l'infrastructure afin de surveiller les communications réseau et d'identifier les comportements suspects au niveau de la DMZ.

### 4. Exploitation des journaux du pare-feu

La remontée des journaux générés par pfSense a été configurée pour disposer d'une meilleure visibilité sur les flux autorisés ou bloqués par les règles de filtrage.

### 5. Surveillance de l'intégrité des fichiers

La fonctionnalité **FIM (File Integrity Monitoring)** de Wazuh a été configurée afin de suivre les modifications effectuées dans certains répertoires sensibles.

### 6. Enrichissement des investigations avec VirusTotal

Une intégration avec VirusTotal a été explorée afin de compléter l'analyse de certains fichiers ou indicateurs suspects à l'aide de renseignements externes sur les menaces.

### 7. Mise en place de notifications par courrier électronique

Un mécanisme d'envoi de notifications par e-mail a été configuré afin de faciliter la transmission de certaines alertes de sécurité.

## 🔬 Validation et environnement de test

Les expérimentations ont été réalisées dans un laboratoire virtualisé et contrôlé.

Les tests ont notamment permis d'examiner :

- La visibilité et l'accessibilité du honeypot depuis une machine de test.
- L'enregistrement des tentatives de connexion.
- La remontée des journaux vers les outils de supervision.
- La réception des événements provenant des systèmes surveillés.
- La consultation des alertes à travers Wazuh Dashboard.

Ces expérimentations ont été conduites dans un cadre pédagogique afin d'évaluer le fonctionnement des différents composants déployés.

## 🧰 Technologies et outils utilisés

| Domaine | Solutions utilisées |
|---|---|
| Virtualisation | VMware |
| Pare-feu et segmentation | pfSense |
| Détection d'intrusion réseau | Suricata |
| Honeypot | Cowrie |
| SIEM / XDR | Wazuh |
| Systèmes d'exploitation | Ubuntu Server, Windows Server, Kali Linux |
| Supervision et visualisation | Wazuh Dashboard |
| Renseignement sur les menaces | VirusTotal |
| Gestion des identités | Active Directory |

## 📈 Compétences développées

La réalisation de ce projet m'a permis d'approfondir plusieurs aspects techniques liés à la sécurité des infrastructures informatiques :

- La conception d'une architecture réseau segmentée.
- L'administration et la sécurisation d'environnements virtualisés.
- Le déploiement d'une solution SIEM open source.
- La collecte, la centralisation et l'analyse des journaux.
- L'intégration de mécanismes de détection réseau et système.
- L'utilisation d'un honeypot pour l'observation des activités suspectes.
- La mise en relation de différents outils de cybersécurité au sein d'une même infrastructure.

## 🚧 Limites actuelles et évolutions envisagées

Bien que le projet ait atteint un stade fonctionnel et ait été soutenu dans le cadre de mon parcours académique, plusieurs axes d'amélioration peuvent être étudiés :

- Automatiser le déploiement et la configuration des différentes machines.
- Approfondir la corrélation des événements provenant de Cowrie, Suricata, pfSense et Wazuh.
- Concevoir des tableaux de bord personnalisés pour améliorer la lecture des incidents.
- Compléter l'enrichissement des alertes avec d'autres sources de renseignement sur les menaces.
- Explorer d'autres moyens de notification, notamment les SMS.
- Renforcer les scénarios de test et la documentation des résultats expérimentaux.
- Étudier l'automatisation de certaines opérations de réponse aux incidents.

Ces éléments correspondent à des perspectives d'évolution et non à des fonctionnalités déjà finalisées.

## 🎓 Cadre académique

Ce projet s'inscrit dans le cadre de mon projet de fin d'année en réseaux et sécurité informatique.

Il constitue une application pratique des connaissances acquises en administration système, sécurité réseau, détection d'intrusion et supervision des événements de sécurité.

## ⚠️ Cadre d'utilisation

Cette infrastructure a été conçue à des fins pédagogiques, de recherche et d'expérimentation.

Tout déploiement ou toute reproduction des scénarios de test doit être effectué dans un environnement maîtrisé et avec les autorisations nécessaires.
