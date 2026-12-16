# DNS BIND9 et messagerie interne iRedMail

**Contexte :** laboratoire de formation ou projet de pratique, documenté dans un compte rendu.

## Objectif

Rendre une messagerie interne accessible par nom et vérifier plusieurs parcours de réception et d’envoi.

## Mise en œuvre

J’ai configuré BIND9 et les enregistrements A, MX et PTR utiles à la messagerie, puis déployé iRedMail sous Debian avec Roundcube et un client Outlook.

## Vérification documentée

Les trois résolutions DNS ont été vérifiées. L’envoi et la réception internes ont fonctionné, y compris d’Outlook vers Roundcube. La délivrabilité vers Internet ne fait pas partie de cette preuve.
