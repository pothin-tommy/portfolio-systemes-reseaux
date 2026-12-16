# Répartition de charge avec HAProxy

**Contexte :** laboratoire de formation ou projet de pratique, documenté dans un compte rendu.

## Objectif

Répartir le trafic entre plusieurs serveurs web Debian tout en conservant une base de données commune.

## Mise en œuvre

J’ai configuré HAProxy devant des serveurs Nginx/PHP utilisant la même base MariaDB.

## Vérification documentée

Les vérifications ont confirmé l’accès aux serveurs web et l’écriture d’un message dans la base partagée. Ce TP ne prétend pas démontrer la haute disponibilité de la base.
