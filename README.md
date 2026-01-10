# 📦 Module Odoo – Boîte à Idées (Idea Box)

## 🧠 Description

**Idea Box** est un module Odoo permettant aux utilisateurs de proposer, suivre et gérer des idées d’amélioration au sein d’une organisation.  
Il met en place un workflow simple avec validation, suivi d’état et communication interne grâce à l’intégration avec le module **mail** d’Odoo.

Ce module est idéal pour :
- encourager l’innovation interne,
- centraliser les propositions d’amélioration,
- suivre l’avancement des idées de manière structurée.

---

## ⚙️ Fonctionnalités

- Soumission d’idées par les utilisateurs
- Description détaillée de chaque idée
- Attribution automatique du proposeur
- Workflow d’état :
  - 📝 Brouillon (Draft)
  - ✅ Confirmée
  - ✔️ Terminée
  - ❌ Annulée
- Boutons d’actions dans la vue formulaire
- Vue Kanban pour le suivi visuel
- Suivi des changements (tracking) via le module mail
- Activités et chatter intégrés

---

## 🏗️ Structure du module
idea_box/
│
├── models/
│ └── idea.py
├── security/
│ └── ir.model.access.csv
├── views/
│ └── idea_views.xml
├── init.py
└── manifest.py
