# Sécuriser l’accès d’administration à un bastion Debian

**Contexte :** projet personnel. Je voulais distinguer l’accès aux machines d’administration du trafic courant et conserver un accès de secours indépendant.

## Ce que j’ai mis en place

- Un bastion Debian dédié dans le réseau d’administration.
- Un accès SSH par clé protégée par une phrase secrète, avec authentification par mot de passe désactivée sur le bastion.
- Un portail Teleport accessible en interne, en HTTPS. Le bastion est enregistré comme ressource SSH.
- Un chemin local de secours pour l’hyperviseur, distinct de Teleport.

## Vérification réalisée

Depuis mon poste, j’ai ouvert le portail interne, vérifié que le bastion apparaissait dans les ressources et lancé une session SSH avec mon compte. L’invite du shell était accessible. Cette vérification valide l’accès au bastion via Teleport, pas l’ensemble des VM ni un accès depuis Internet.

## Ce que je retiens

Le bastion sert de point d’administration ; Teleport centralise l’accès aux ressources déclarées. Conserver un chemin de secours séparé évite de dépendre d’un seul service pour intervenir sur l’hyperviseur.
