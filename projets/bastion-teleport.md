# Sécuriser l’accès d’administration à un bastion Debian

**Contexte :** projet personnel. Je voulais distinguer l’accès aux machines d’administration du trafic courant et conserver un accès de secours indépendant.

## Ce que j’ai mis en place

- Un bastion Debian dédié dans le réseau d’administration.
- Un accès SSH par clé protégée par une phrase secrète, avec authentification par mot de passe désactivée sur le bastion.
- Un portail Teleport accessible en interne, en HTTPS. Le bastion est enregistré comme ressource SSH.
- Un chemin local de secours pour l’hyperviseur, distinct de Teleport.

## Bilan

Accès réussi : depuis mon poste, j’ai ouvert Teleport en HTTPS, sélectionné le bastion et obtenu une session SSH avec mon compte.
