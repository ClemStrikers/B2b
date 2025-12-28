FR : *Ce projet a été créé dans le cadre du programme 42 par clempaol.*

## Description

Born2beRoot est un projet d'administration système qui vise à présenter les éléments fondamentaux de la virtualisation et de la configuration des serveurs. L'objectif est de créer une machine virtuelle sécurisée, de partitionner les disques avec LVM, de configurer un pare-feu, de mettre en œuvre des politiques strictes en matière de mots de passe et de mettre en place un script de surveillance.

Ce projet nécessite la configuration d'un serveur sans interface graphique, en veillant à ce que seuls les services nécessaires soient exécutés afin de minimiser les risques de sécurité.

## Instructions

1.  **Vérification de la signature** :
- À la racine de ce référentiel se trouve un fichier nommé `signature.txt`.
    - Ce fichier contient la signature SHA1 du disque de la machine virtuelle (fichier `.vdi`).
- Utilisez la commande `shasum <chemin_vers_le_fichier_vdi>` (ou équivalent) sur votre machine locale pour comparer la signature avec celle du fichier. Elles doivent correspondre parfaitement.

2.  **Exécution de la VM** :
- Ouvrez VirtualBox.
    - Démarrez la machine virtuelle nommée « clempaol42 ».
- Connectez-vous avec l'utilisateur « clempaol » ou « root ».
- Le service SSH fonctionne sur le port 4242. Vous pouvez vous connecter via : « ssh clempaol@localhost -p 4242 ».

## Ressources

* **Documentation officielle** :
    * [Manuel de l'administrateur Debian](https://debian-handbook.info/)
    * [Manuel UFW (Uncomplicated Firewall)](https://wiki.ubuntu.com/UncomplicatedFirewall)
    * [Wiki AppArmor](https://gitlab.com/apparmor/apparmor/-/wikis/home)
    * [Guide LVM (Logical Volume Manager)](https://tldp.org/HOWTO/LVM-HOWTO/)

* **Utilisation de l'IA** :
* * Utilisée pour clarifier les concepts relatifs au partitionnement LVM et à la syntaxe des scripts bash pour la partie surveillance.

## Description du projet et choix

### Choix du système d'exploitation : Debian ou Rocky

Pour ce projet, j'ai choisi **Debian** (Stable).

* **Debian** :
    * *Avantages* : Réputé pour sa stabilité à toute épreuve, son vaste référentiel de paquets (`apt`) et le soutien massif de sa communauté. Il est largement utilisé pour les serveurs.
    * *Inconvénients* : Les paquets logiciels de la branche « stable » peuvent être plus anciens que ceux des distributions à publication continue.
* **Rocky Linux** :
    * *Avantages* : binaire compatible en aval avec RHEL (Red Hat Enterprise Linux). Idéal pour les environnements d'entreprise qui ont besoin de la compatibilité RHEL sans le coût. Utilise `dnf`/`yum`.
    * *Inconvénients* : peut être plus complexe à configurer pour les débutants, en particulier en ce qui concerne les politiques SELinux.
* [cite_start]**Raison du choix** : comme recommandé dans le sujet, Debian est excellent pour les nouveaux administrateurs système[cite: 80]. Il offre un équilibre entre sécurité et facilité de gestion des paquets via `apt` et `aptitude`.

### Module de sécurité : AppArmor vs SELinux

Comme j'ai choisi Debian, le module de sécurité par défaut est **AppArmor**.

* **AppArmor (Application Armor)** : 
    * Il lie les attributs de contrôle d'accès aux programmes plutôt qu'aux utilisateurs.
    * Il utilise un contrôle d'accès obligatoire (MAC) basé sur le chemin d'accès.
    * *Comparaison* : il est généralement considéré comme plus facile à apprendre et à configurer que SELinux, car les fichiers de profil sont lisibles par l'homme.
* **SELinux (Security-Enhanced Linux)** :
    * Par défaut sur Rocky/RHEL.
    * Utilise un système d'étiquetage (inodes) pour le MAC.
    * *Comparaison* : plus granulaire et plus puissant, mais nettement plus complexe à dépanner et à configurer correctement.

### Pare-feu : UFW vs Firewalld

J'ai implémenté **UFW** (Uncomplicated Firewall).

* **UFW** :
    * Standard sur les systèmes Debian/Ubuntu.
    * Conçu pour être une interface facile à utiliser pour `iptables`/`nftables`.
    * *Comparaison* : Parfait pour les configurations de serveurs simples où l'objectif est d'autoriser/refuser facilement des ports (comme 4242).
* **Firewalld** :
    * Par défaut sur Rocky/RHEL.
    * Utilise le concept de « zones » et de services.
    * *Comparaison* : spécifique à l'écosystème Red Hat, gestion dynamique sans redémarrer le pare-feu, mais légèrement plus verbeux pour les tâches de base.

### Virtualisation : VirtualBox vs UTM

J'ai utilisé **VirtualBox**.

* **VirtualBox** :
    * Un puissant produit de virtualisation x86 et AMD64/Intel64 destiné aux entreprises et aux particuliers.
    * [cite_start]*Raison* : Il s'agit du logiciel obligatoire pour le projet (sauf sur Apple Silicon) [cite: 67] et de la norme industrielle en matière de virtualisation locale.
* **UTM** :
    * Un outil de virtualisation conçu principalement pour les appareils macOS (en particulier Apple Silicon M1/M2/M3) utilisant QEMU.
    * *Raison* : Uniquement requis si la machine hôte ne peut pas exécuter VirtualBox.

### Points forts de la configuration

* **Partitionnement** : Au moins 2 partitions cryptées utilisant LVM (Logical Volume Manager) pour permettre un redimensionnement flexible des volumes.
* **SSH** : configuré sur le port **4242**, avec connexion root désactivée pour des raisons de sécurité.
* **Politique en matière de mots de passe** : règles strictes appliquées (expiration tous les 30 jours, minimum de 2 jours, avertissement 7 jours, exigences en matière de majuscules/minuscules/chiffres/répétition maximale).
* **Sudo** : configuré pour limiter les tentatives d'authentification, enregistrer toutes les entrées/sorties dans `/var/log/sudo/` et exiger TTY.

Eng : *This project has been created as part of the 42 curriculum by clempaol.*

## Description

Born2beRoot is a System Administration project that aims to introduce the fundamental building blocks of virtualization and server configuration. The goal is to create a secure virtual machine, partitioning disks with LVM, configuring a firewall, implementing strict password policies, and setting up a monitoring script.

This project requires setting up a server with no graphical interface, ensuring that only the necessary services are running to minimize security risks.

## Instructions

1.  **Signature Check**: 
    - Located at the root of this repository is a file named `signature.txt`.
    - This file contains the SHA1 signature of the virtual machine disk (`.vdi` file).
    - Use the command `shasum <path_to_vdi_file>` (or equivalent) on your local machine to compare the signature with the one in the file. They must match perfectly.

2.  **Running the VM**:
    - Open VirtualBox.
    - Start the Virtual Machine named `clempaol42`.
    - Login with the user `clempaol` or `root`.
    - The SSH service is running on port 4242. You can connect via: `ssh clempaol@localhost -p 4242`.

## Resources

* **Official Documentation**:
    * [Debian Administrator's Handbook](https://debian-handbook.info/)
    * [UFW (Uncomplicated Firewall) Manual](https://wiki.ubuntu.com/UncomplicatedFirewall)
    * [AppArmor Wiki](https://gitlab.com/apparmor/apparmor/-/wikis/home)
    * [LVM (Logical Volume Manager) Guide](https://tldp.org/HOWTO/LVM-HOWTO/)

* **AI Usage**:
    * * Used to clarify concepts regarding LVM partitioning and bash scripting syntax for the monitoring part.

## Project Description & Choices

### Operating System Choice: Debian vs Rocky

For this project, I chose **Debian** (Stable).

* **Debian**:
    * *Pros*: Known for its rock-solid stability, vast package repository (`apt`), and massive community support. It is widely used for servers.
    * *Cons*: Software packages in the "stable" branch can be older than in rolling-release distros.
* **Rocky Linux**:
    * *Pros*: A downstream binary compatible with RHEL (Red Hat Enterprise Linux). Great for enterprise environments that need RHEL compatibility without the cost. Uses `dnf`/`yum`.
    * *Cons*: Can be more complex to configure for beginners, especially regarding SELinux policies.
* [cite_start]**Reason for choice**: As recommended in the subject, Debian is excellent for new system administrators[cite: 80]. It provides a balance of security and ease of package management via `apt` vs `aptitude`.

### Security Module: AppArmor vs SELinux

Since I chose Debian, the default security module is **AppArmor**.

* **AppArmor (Application Armor)**: 
    * It binds access control attributes to programs rather than to users.
    * It uses path-based Mandatory Access Control (MAC).
    * *Comparison*: It is generally considered easier to learn and configure than SELinux because the profile files are human-readable.
* **SELinux (Security-Enhanced Linux)**:
    * Default on Rocky/RHEL.
    * Uses a labeling system (inodes) for MAC.
    * *Comparison*: More granular and powerful, but significantly more complex to troubleshoot and configure correctly.

### Firewall: UFW vs Firewalld

I implemented **UFW** (Uncomplicated Firewall).

* **UFW**:
    * Standard on Debian/Ubuntu systems.
    * Designed to be an easy-to-use interface for `iptables`/`nftables`.
    * *Comparison*: Perfect for simple server setups where the goal is to easily allow/deny ports (like 4242).
* **Firewalld**:
    * Default on Rocky/RHEL.
    * Uses the concept of "zones" and services.
    * *Comparison*: specific to the Red Hat ecosystem, dynamic management without restarting the firewall, but slightly more verbose for basic tasks.

### Virtualization: VirtualBox vs UTM

I used **VirtualBox**.

* **VirtualBox**:
    * A powerful x86 and AMD64/Intel64 virtualization product for enterprise and home use.
    * [cite_start]*Reason*: It is the mandatory software for the project (unless on Apple Silicon) [cite: 67] and is the industry standard for local virtualization.
* **UTM**:
    * A virtualization tool designed primarily for macOS devices (especially Apple Silicon M1/M2/M3) using QEMU.
    * *Reason*: Only required if the host machine cannot run VirtualBox.

### Configuration Highlights

* **Partitioning**: At least 2 encrypted partitions using LVM (Logical Volume Manager) to allow flexible resizing of volumes.
* **SSH**: Configured on port **4242**, with root login disabled for security.
* **Password Policy**: Strict rules enforced (expiry every 30 days, minimum days 2, warning 7 days, uppercase/lowercase/numeric/max-repeat requirements).
* **Sudo**: configured to limit authentication attempts, log all inputs/outputs to `/var/log/sudo/`, and require TTY.