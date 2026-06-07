# 🧠 Assistant RAG pour la gestion de crise

## 📌 Présentation générale

Ce projet consiste en la création d’un **assistant intelligent basé sur une architecture RAG (Retrieval-Augmented Generation)** dédié à l’accompagnement des équipes dans les situations de **gestion de crise**.

L’objectif est de permettre aux utilisateurs de :

- interroger rapidement une **base documentaire stratégique**
- accéder aux **procédures et plans de gestion de crise**
- obtenir des **réponses contextualisées à partir de documents internes**
- faciliter la **prise de décision en situation critique**

Le système combine :

- **recherche sémantique dans une base documentaire**
- **modèles de langage (LLM)**
- **indexation vectorielle**

afin de fournir des réponses **pertinentes, rapides et exploitables**.

---

# 🔐 Approche & confidentialité des données

Les environnements de gestion de crise impliquent souvent des **documents sensibles ou confidentiels** (procédures internes, rapports d’incident, plans de continuité).

L’architecture du projet a donc été pensée pour garantir une **gestion sécurisée des informations**.

### Principes clés

- utilisation d’une **base documentaire contrôlée**
- accès restreint aux documents
- séparation des privilèges utilisateurs
- maîtrise des flux d’information

### Bénéfices

- protection des données sensibles
- contrôle de l'accès aux documents critiques
- fiabilité des informations utilisées par l’assistant

---

# ⚙️ Fonctionnement général

Le système repose sur une architecture **RAG**, qui combine :

1. **recherche dans une base documentaire**
2. **génération de réponse par modèle de langage**

Le pipeline global de traitement est détaillé ci-dessous.

---

# 📤 1. Importation des documents

Les documents liés à la gestion de crise sont intégrés dans la base de connaissance.

Types de documents possibles :

- procédures internes
- plans de gestion de crise
- guides opérationnels
- rapports d'incidents
- documents réglementaires
- documents stratégiques

Ces documents constituent la **source d'information principale de l'assistant**.

---

# 📚 2. Prétraitement et segmentation

Avant d’être indexés, les documents subissent plusieurs traitements :

- extraction du texte
- nettoyage du contenu
- découpage en segments (*chunks*)
- structuration de l'information

Objectif : permettre une **recherche sémantique plus précise**.

---

# 🔎 3. Indexation vectorielle

Chaque segment de document est converti en **embedding vectoriel**.

Ces embeddings sont stockés dans une **base vectorielle**, permettant :

- la recherche sémantique
- l’identification des passages pertinents
- la récupération rapide d'informations

---

# 💬 4. Requête utilisateur

L'utilisateur interagit avec l'assistant via une **interface conversationnelle**.

Exemples de requêtes :

- *Quelle est la procédure à suivre en cas d'incident majeur ?*
- *Quelles sont les premières actions lors d'une cyberattaque ?*
- *Qui doit être alerté lors d'une crise opérationnelle ?*

La requête est transformée en **embedding** afin d’être comparée aux documents indexés.

---

# 📥 5. Recherche contextuelle

Le système effectue une **recherche sémantique** dans la base vectorielle afin de récupérer :

- les documents les plus pertinents
- les passages associés à la requête

Ces éléments servent de **contexte** pour la génération de la réponse.

---

# 🧠 6. Génération de la réponse

Le modèle de langage génère une réponse en combinant :

- la requête utilisateur
- les documents récupérés
- le contexte de gestion de crise

La réponse produite est :

- contextualisée
- structurée
- basée sur les documents disponibles

---

# 🖥 Interface utilisateur

Le système propose une **interface interactive** permettant d’exploiter les capacités de l’assistant.

## Fonctionnalités principales

Les utilisateurs peuvent :

- poser des **questions à l’assistant**
- consulter les **réponses générées**
- visualiser les **sources utilisées**
- parcourir les documents associés

L’interface facilite l'accès rapide à l'information en situation de crise.

---

# 👤 Gestion des rôles et privilèges

Le système distingue **deux types d’utilisateurs** avec des privilèges différents.

## Utilisateur standard

Un utilisateur standard peut :

- interroger l’assistant
- consulter les réponses générées
- accéder aux documents associés aux réponses
- utiliser la base documentaire existante

Il ne peut pas modifier la base de connaissances.

---

## Administrateur

L’administrateur dispose de privilèges supplémentaires lui permettant de gérer le système.

Fonctionnalités administrateur :

- ajout de nouveaux documents dans la base
- suppression ou mise à jour de documents
- réindexation de la base documentaire
- gestion des accès utilisateurs

Ce rôle permet de maintenir la **qualité et la pertinence des informations utilisées par l’assistant**.

---

# 📦 Exploitation des résultats

Les réponses générées peuvent être utilisées pour :

- support aux cellules de crise
- consultation rapide de procédures
- préparation de scénarios de crise
- formation des équipes
- documentation interne

---

# ✅ Résumé du pipeline

1. Importation des documents  
2. Prétraitement et segmentation  
3. Génération des embeddings  
4. Indexation dans la base vectorielle  
5. Requête utilisateur  
6. Recherche sémantique  
7. Génération de réponse via LLM  
8. Restitution avec sources  

---

# 🚨 Cas d’usage

Ce type d’assistant peut être utilisé dans plusieurs contextes :

- gestion de cyberattaques
- incidents industriels
- crises sanitaires
- gestion d’incidents opérationnels
- communication de crise
- support aux cellules de décision

---

# 🛠 Stack technique (vue d’ensemble)

Le projet s’appuie sur plusieurs technologies d’intelligence artificielle et de traitement de données :

- **Architecture RAG**
- **LLM (Large Language Model)**
- **Embeddings vectoriels**
- **Base de données vectorielle**
- **Recherche sémantique**
- **Traitement du langage naturel (NLP)**
- **Interface conversationnelle**
