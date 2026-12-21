# Overide

Un poste de pilotage pour tes agents de code. Overide lance Claude Code dans tes projets, range tes agents par équipes qui apprennent de leurs erreurs, et te montre d'un coup d'œil qui travaille et qui t'attend.

Overide est en **test privé** : il s'ouvre avec une clé de test.

## Installer

1. Télécharge `Overide-Setup-x.y.z.exe` dans la [dernière version](https://github.com/forbazk/overide-releases/releases/latest).
2. Lance-le. Windows affiche « Windows a protégé votre ordinateur », parce que l'installateur n'est pas encore signé : clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Au premier lancement, colle ta clé de test.

Il faut Windows 10 ou 11, en 64 bits. Ensuite Overide se met à jour tout seul.

## Ce qu'il te faut

- **Claude Code**, installé et connecté à ton propre compte Claude : [guide d'installation](https://code.claude.com/docs/en/setup).
- **Ta clé de test**, donnée par la personne qui t'invite.

La clé de test ouvre seulement Overide. Elle ne donne accès à aucun compte : tes agents tournent sur ton PC, avec ton compte Claude.

## Terminal et vue claire

- **Terminal** : Claude Code tel quel, avec ton abonnement Claude. C'est le mode à utiliser par défaut.
- **Vue claire** : la conversation mise en forme, les accords dans Overide. Elle est faite avec le Claude Agent SDK, et les règles d'Anthropic lui demandent une clé d'API : ajoute la tienne dans **Réglages**. Elle est facturée à l'usage sur ton compte [Claude Console](https://platform.claude.com/settings/keys), et chiffrée par Windows sur ton PC.

## Ce qu'Overide envoie

Rien sur toi. Overide contacte seulement GitHub, pour chercher ses mises à jour et vérifier que ta clé de test est toujours valable. Tes agents parlent à Anthropic avec ton compte, comme quand tu lances Claude Code toi-même.

Tes réglages et l'expérience de tes équipes restent dans `%APPDATA%\Overide`.

## Désinstaller

Paramètres Windows, Applications, Overide, Désinstaller. Le dossier `%APPDATA%\Overide` reste : supprime-le si tu ne veux rien garder.

## Un souci

Préviens la personne qui t'a donné ta clé, avec la version affichée en bas à gauche d'Overide.

---

Overide est un logiciel indépendant. Il n'est ni édité ni soutenu par Anthropic. Claude et Claude Code sont des marques d'Anthropic.
