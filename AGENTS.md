# AdPeace – Directives d’ingénierie

## Objectif du projet
AdPeace fournit une expérience YouTube sans publicité sur plusieurs plateformes
en bloquant ou en sautant les publicités et les segments sponsorisés,
sans utiliser de code propriétaire de YouTube.

## Principes fondamentaux
- Priorité à l’utilisateur
- Aucune publicité, aucun traçage, aucune revente de données
- Fonctionnement uniquement côté client (aucun proxy vidéo)
- Maintenabilité > hacks
- Architecture explicite, pas de magie cachée

## Contraintes légales
- NE PAS utiliser les SDK propriétaires de YouTube
- NE PAS modifier les applications officielles YouTube
- NE PAS utiliser les marques ou logos de Google dans le code ou l’UI
- L’application se comporte comme un client indépendant ou une amélioration du navigateur

## Ce que Codex ne doit PAS décider seul
- Changements d’architecture
- Responsabilités inter-modules
- Nouvelles couches de persistance
- Placement de la logique métier

Toujours demander avant de modifier la structure.
