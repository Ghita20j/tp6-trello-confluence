# TP6 — Collaborer avec Trello et Confluence

**Module DevOps — Pr. Imane Chlioui (EMSI)**
**Étudiante :** Ghita Jourane — scénario fil rouge : projet **RoomBook**

| Outil | Adresse |
|---|---|
| Tableau Trello | https://trello.com/b/UhjBmS1u/roombook-sprint-1 |
| Espace Confluence | https://gjourane.atlassian.net/wiki/spaces/ROOM/overview |

Travail réalisé seule : tous les rôles (Product Owner, Scrum Master, développeuse, rédactrice) ont été assumés par la même personne. Captures dans [`captures/`](captures).

## Partie 1 — Trello
- Tableau **RoomBook – Sprint 1**, visibilité *Espace de travail*.
- Flux en 5 listes : **Backlog → À faire (Sprint) → En cours → En revue → Terminé**.
- 8 cartes rédigées en user stories, étiquettes **Front**, **Back**, **Bug**, **Doc**, **DevOps**.
- Carte « Se connecter » enrichie : description avec critères d'acceptation, checklist *Définition de terminé* (3 éléments), échéance, commentaire avec mention, lien vers la page Confluence *Exigences produit*.
- **Automatisation** :
  1. *Quand une carte est déplacée dans « Terminé » → marquer la carte comme terminée et cocher tous les éléments de la checklist « Définition de terminé ».*
  2. *Quand une carte est ajoutée à « En cours » → le membre qui l'a déplacée rejoint la carte.*
- Sprint planifié (cartes priorisées puis déplacées dans *À faire (Sprint)*, membres assignés), avancement simulé jusqu'à *Terminé* (checklist 3/3 cochée automatiquement), filtres, historique *Activité*, Power-Up Calendrier.

### Question : pourquoi une liste « En revue » distincte de « En cours » ?
Une carte terminée par le développeur n'est pas encore validée : le code doit être relu par un autre membre avant d'être considéré comme fini. La liste « En revue » correspond à la **pull request** vue dans le cours Git : le développeur ouvre la PR et déplace la carte en revue ; le relecteur approuve et fusionne, puis déplace la carte dans « Terminé ». Elle rend visible le travail en attente de relecture.

## Partie 2 — Confluence (espace `ROOM`)
Arborescence :
- **RoomBook** (accueil) : présentation, tableau de l'équipe, liens utiles (GitHub, Trello), pages enfants, règles de fonctionnement
  - **Spécifications** → *Exigences produit* (modèle, statut EN REVUE, contexte, exigences avec priorités Must / Should / Nice to have), *User stories du sprint 1*
  - **Architecture** → *Schéma de la base de données*
  - **Réunions** → *2026-12-17 · Sprint planning* (participants, objectifs, décisions, tâches assignées et datées), *2026-12-21 · Post-mortem double réservation*
  - **Décisions** → *Choix de la base de données* (contexte, comparaison PostgreSQL / MySQL / MongoDB, décision : PostgreSQL 16)
  - **Guides techniques** → *Installer le projet en local* (sommaire, prérequis, 4 étapes avec blocs de code Bash, avertissement sur les secrets, section dépliable « Problèmes fréquents »)
- Collaboration : commentaire en ligne résolu, commentaire de page, historique des versions, suivi de page.

## Partie 3 — Relier Trello et Confluence
- Tableau Trello affiché dans la page d'accueil Confluence (Smart Link).
- Lien de la page *Exigences produit* dans la carte « Se connecter ».
- Règles de fonctionnement de l'équipe formalisées sur la page d'accueil.

## Partie 4 — Bug en production
- Carte **Bug : double réservation d'une salle** (étiquette Bug, étapes de reproduction, résultat attendu / obtenu, échéance à 48 h, assignée), placée en haut du sprint puis menée jusqu'à *Terminé*.
- Page **post-mortem** factuelle : chronologie, cause probable (vérification et enregistrement non atomiques), correction (contrainte d'unicité + transaction), actions préventives (test automatisé de réservations simultanées). Liens croisés entre la carte et la page.
