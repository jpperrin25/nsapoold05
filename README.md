# Piscine SysAdmin — Day 05 : préparation à Ansible

Cette journée introduit l'automatisation de la configuration d'un serveur Debian avec Ansible et la notion d'idempotence.

**État : environnement initial préparé ; réalisation des rôles et validation finale à poursuivre.**

## Travail réalisé

- Lecture du sujet et du kickoff : inventaire, playbook, rôles, modules déclaratifs et exécution locale.
- Préparation d'un laboratoire distinct des journées précédentes.
- Création de la VM `DAY05-ANSIBLE-SERVER` et installation de Debian 13.8.
- Création et vérification du snapshot **`DAY05-00-DEBIAN-FRESH`**, conservé comme point de restauration avant configuration Ansible.
- Définition du cycle de travail : configuration automatisée, contrôles fonctionnels, seconde exécution pour vérifier l'idempotence, puis retour à l'état propre pour l'évaluation.

## Suite prévue par le sujet

- Préparer `host.ini`, `playbook.yml` et les rôles Ansible.
- Automatiser le hostname, l'utilisateur `marvin`, le message de bienvenue et les paquets de base.
- Déployer **Nginx, PHP et MariaDB**, puis les ressources applicatives fournies.
- Vérifier une seconde exécution sans modification inutile, avec l'objectif **`changed=0`**.

Ces étapes sont des objectifs à réaliser : aucun résultat d'autograder ni succès d'idempotence n'est déclaré à ce stade.

**Outils étudiés :** Debian · VirtualBox / VBoxManage · Bash · Ansible · YAML · Nginx · PHP · MariaDB.

## À propos de ce dépôt

Ce dépôt documente la préparation réellement effectuée. Il ne contient pas encore de playbook ; les VM, disques et secrets ne sont pas versionnés.

**Auteur :** Jean-Philippe Perrin.
