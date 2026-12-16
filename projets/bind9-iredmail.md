# DNS BIND9 et messagerie interne iRedMail

**Contexte :** laboratoire de formation ou projet de pratique, documenté dans un compte rendu.

## Objectif

Rendre une messagerie interne accessible par nom et vérifier plusieurs parcours de réception et d’envoi.

## Mise en œuvre

J’ai configuré BIND9 et les enregistrements A, MX et PTR utiles à la messagerie, puis déployé iRedMail sous Debian avec Roundcube et un client Outlook.

## Bilan

TP réussi : les enregistrements DNS ont été vérifiés et la messagerie interne a fonctionné, y compris d’Outlook vers Roundcube.
