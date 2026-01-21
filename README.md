# Projet Systèmes Embarqués – *Worldwide Weather Watcher*
<!--
<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/0/05/Weather_station.jpg" alt="Station météo embarquée" style="max-width:100%;">
</p>
-->

## Sommaire

1. [Présentation du projet](#1-présentation-du-projet)
2. [Contexte et objectifs](#2-contexte-et-objectifs)
3. [Matériel et technologies](#3-matériel-et-technologies)
4. [Fonctionnement global](#4-fonctionnement-global)
5. [Modes de fonctionnement](#5-modes-de-fonctionnement)
6. [Organisation du code](#6-organisation-du-code)
7. [Structure du projet](#7-structure-du-projet)

---

## 1. Présentation du projet

**Worldwide Weather Watcher** est un projet de **programmation embarquée**.

Il consiste à concevoir un **prototype de station météo embarquée** destinée à être installée sur des navires.
Cette station permet de mesurer différents paramètres environnementaux influençant la formation de catastrophes naturelles (tempêtes, cyclones, etc.).

Les données collectées peuvent être :

* exploitées en temps réel,
* sauvegardées pour une analyse ultérieure.

---

## 2. Contexte et objectifs

Le projet est initié par l’**Agence Internationale pour la Vigilance Météorologique (AIVM)**.

L’objectif est de développer une station météo :

* **simple et efficace**
* **fiable**
* **pilotable par un membre de l’équipage**
* **facilement maintenable**

---

## 3. Matériel et technologies

### Microcontrôleur

* **Arduino – ATmega328**

### Technologies utilisées

* Programmation embarquée en **C / C++**
* Utilisation des bus de communication :

  * **I2C**
  * **SPI**
  * **UART**
* Gestion :

  * des interruptions
  * de la mémoire
  * de la pile
  * du temps réel (RTC)

---

## 4. Fonctionnement global

Le système repose sur :

* une **boucle principale** exécutée par le microcontrôleur,
* une **gestion par modes de fonctionnement**,
* une **architecture logicielle modulaire** facilitant la maintenance,
* des **fonctions utilitaires** et des **variables globales partagées**.

Les interactions utilisateur sont réalisées à l’aide de **boutons poussoirs**, permettant de changer dynamiquement le comportement du système.

---

## 5. Modes de fonctionnement

Le système dispose de **4 modes de fonctionnement préprogrammés**, accessibles grâce à une interaction avec les **boutons poussoirs**, soit au démarrage, soit en cours d’exécution.

---

### 🔵 Mode standard

* **Mode par défaut**
* Activé lorsque le système démarre **sans bouton pressé**

Fonctionnalités :

* Acquisition des données des capteurs
* Traitement des mesures
* Sauvegarde des données
* Fonctionnement normal et continu de la station météo

Ce mode sert de **référence** pour l’accès aux autres modes.

---

### 🟡 Mode configuration

* Activé lorsque le système démarre avec le **bouton rouge pressé**

Fonctionnalités :

* Configuration des paramètres du système
* **Acquisition des capteurs désactivée**

⏱️ **Sécurité** :
Après **30 minutes sans activité**, le système bascule automatiquement en **mode standard**.

---

### 🟠 Mode maintenance

* Accessible depuis :

  * le **mode standard**
  * le **mode économique**

Activation :

* Appui **long (5 secondes)** sur le **bouton rouge**

Fonctionnalités :

* Accès aux données des capteurs via l’**interface série**
* Remplacement sécurisé de la **carte SD**
* Prévention de la corruption des données

Sortie du mode :

* Appui **long (5 secondes)** sur le **bouton rouge**
* Retour vers le **mode précédent**

---

### 🟢 Mode économique

* Accessible **uniquement depuis le mode standard**

Activation :

* Appui **long (5 secondes)** sur le **bouton vert**

Objectif :

* **Réduction de la consommation énergétique**
* Désactivation de certains capteurs et traitements non essentiels

Sortie du mode :

* Appui **long (5 secondes)** sur le **bouton rouge**
* Retour en **mode standard**

---

## 6. Organisation du code

Le code est structuré de manière modulaire afin d’améliorer la lisibilité et la maintenabilité :

* Gestion des **modes de fonctionnement**
* Centralisation des **variables globales**
* Fonctions utilitaires communes
* Fichiers d’en-tête clairs et bien séparés
* Point d’entrée unique via le sketch Arduino

---

## 7. Structure du projet

```
C:.
│
├─ .gitattributes        # Configuration Git
├─ README.md             # Documentation du projet
│
├─ sketch_oct22a.ino     # Programme principal Arduino
│
├─ const.h               # Constantes globales du système
│
├─ globals.h             # Déclarations des variables globales
├─ globals.cpp           # Définitions des variables globales
│
├─ mode.h                # Déclarations liées aux modes de fonctionnement
├─ mode.cpp              # Implémentation des modes
│
├─ utils.h               # Fonctions utilitaires
└─ utils.cpp             # Implémentation des fonctions utilitaires
```
