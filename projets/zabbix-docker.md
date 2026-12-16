# Supervision avec Zabbix et Docker

**Contexte :** travail pratique réalisé en formation TSSR, en environnement de laboratoire.

## Mise en œuvre

J’ai installé le serveur Zabbix sous Docker, mis en place un agent sur une VM Debian et ajouté cette machine dans Zabbix avec un modèle de supervision Linux.

## Vérification documentée

L’interface Zabbix était accessible et l’agent communiquait avec le serveur. J’ai vérifié la remontée des mesures dans les données récentes, notamment la mémoire disponible et l’espace swap.

## Limites

Un élément de collecte restait non pris en charge. La validation porte sur la remontée des métriques ; elle ne constitue pas un test de notification d’incident.
