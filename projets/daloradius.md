# FreeRADIUS, daloRADIUS et MariaDB

**Contexte :** laboratoire de formation ou projet de pratique, documenté dans un compte rendu.

## Objectif

Administrer des comptes RADIUS depuis une interface reliée à une base SQL.

## Mise en œuvre

J’ai configuré FreeRADIUS, MariaDB et daloRADIUS, puis utilisé le mode de diagnostic pour distinguer l’accès à la base d’un refus d’authentification.

## Vérification documentée

Un test a finalement retourné Access-Accept, confirmant la chaîne de test jusqu’à MariaDB. Ce test n’est pas une validation d’un réseau Wi-Fi en production.
