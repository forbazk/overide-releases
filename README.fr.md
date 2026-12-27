# Overide

[English](README.md) · **Français**

Un poste de pilotage pour tes agents de code. Overide lance Claude Code dans tes projets, range tes agents par équipes qui apprennent de leurs erreurs, et te montre d'un coup d'œil qui travaille et qui t'attend.

Overide est en **test privé** : il s'ouvre avec une clé de test.

## Installer

Deux façons, au choix.

### À la main

1. Télécharge `Overide-Setup-x.y.z.exe` dans la [dernière version](https://github.com/forbazk/overide-releases/releases/latest).
2. Lance-le. Windows affiche « Windows a protégé votre ordinateur », parce que l'installateur n'est pas encore signé : clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Au premier lancement, colle la clé reçue (garde Internet branché cette première fois). Elle se lie à ton PC toute seule et n'ouvrira qu'ici.

Il faut Windows 10 ou 11, en 64 bits. Ensuite Overide se met à jour tout seul.

### Avec Claude

Copie le prompt ci-dessous et donne-le à Claude : de préférence à Claude Code, qui fera les étapes lui-même ; sinon à Claude sur claude.ai, qui te guidera pas à pas. Il vérifie ton PC, installe Claude Code s'il manque, télécharge Overide et contrôle son empreinte, propose Blender si tu fais de la 3D, puis t'aide à faire tes premiers réglages. Il te demande ton accord avant chaque installation, et ta clé de test reste à toi : tu la colles toi-même dans Overide.

````text
Aide-moi à installer Overide sur mon PC Windows, de A à Z. Overide est un poste de pilotage pour agents de code : il lance Claude Code dans mes projets, range mes agents par équipes qui apprennent, et me montre qui travaille et qui m'attend. Il est en test privé : j'ai reçu une clé de test, que je collerai moi-même dans Overide. Ne me la demande pas.

Si tu peux lancer des commandes sur mon PC (tu es Claude Code), fais les étapes toi-même. Sinon, guide-moi pas à pas : une étape à la fois, la commande exacte à copier dans PowerShell, puis attends que je te dise ce qu'elle a affiché.

Règles :
- Avant chaque installation, dis en une phrase ce que tu vas installer et pourquoi, et attends mon accord.
- Utilise seulement les sources officielles données ici. Ne désactive ni l'antivirus ni SmartScreen.
- Ne lis jamais mes mots de passe, jetons ou fichiers de connexion, et ne me les demande pas : je fais mes connexions moi-même.
- Ne modifie rien d'autre sur mon PC.

1. Mon PC. Vérifie que j'ai Windows 10 ou 11 en 64 bits (`[Environment]::Is64BitOperatingSystem` et `[Environment]::OSVersion`). Sinon, arrête-toi et dis-le-moi.

2. Claude Code. Regarde s'il est installé (`claude --version`). S'il manque, installe-le en suivant le guide officiel pour Windows : https://code.claude.com/docs/en/setup. Ensuite je lance `claude` une fois dans un terminal pour me connecter avec MON compte Claude ; attends que je confirme. Overide utilise toujours mon compte à moi, jamais celui de quelqu'un d'autre.

3. Overide. Prends la dernière version publiée :
   - lis https://api.github.com/repos/forbazk/overide-releases/releases/latest et repère les fichiers `Overide-Setup-<version>.exe` et `latest.yml` ;
   - télécharge l'installateur dans mon dossier Téléchargements ;
   - vérifie qu'il est intact : `latest.yml` donne son empreinte `sha512` en base64. Calcule celle du fichier avec `[Convert]::ToBase64String([Security.Cryptography.SHA512]::Create().ComputeHash([IO.File]::ReadAllBytes("<chemin de l'installateur>")))` et compare. Si elles diffèrent, supprime le fichier et arrête-toi ;
   - lance l'installateur. Il s'installe pour moi seul, sans droits administrateur, dans `%LOCALAPPDATA%\Programs\Overide`, avec un raccourci sur le bureau. Il n'est pas encore signé : si Windows affiche « Windows a protégé votre ordinateur », je clique moi-même sur « Informations complémentaires » puis « Exécuter quand même ». Lancé avec `/S`, il s'installe sans fenêtre.

4. Blender, seulement si je fais de la 3D : demande-le-moi. Overide montre en direct les modèles 3D sur lesquels mes agents travaillent, et il lui faut Blender pour les fichiers .blend. Regarde s'il est déjà dans `C:\Program Files\Blender Foundation\`. Sinon, propose `winget install --id BlenderFoundation.Blender -e`, ou le site officiel https://www.blender.org/download/.

5. Premier lancement. Ouvre Overide (raccourci « Overide » du bureau). Je choisis « Français » en haut de l’écran de la clé, puis je colle moi-même la clé de test qu'on m'a donnée (avec Internet la première fois) : elle se lie à ce PC toute seule. Ne me demande pas ma clé. Ensuite, aide-moi à le régler :
   - demande-moi dans quel dossier je range mes projets, et dis-moi de l'ajouter dans Réglages → Dossiers surveillés : chacun de ses sous-dossiers devient un projet ;
   - si j'ai des skills Claude Code (dossier `%USERPROFILE%\.claude\skills`), ils apparaissent tout seuls dans la liste Skills ;
   - explique-moi la différence : « Lancer en terminal » utilise mon abonnement Claude ; la « vue claire » demande ma propre clé d'API Anthropic (Réglages), facturée à l'usage. Elle est facultative.

6. Vérification. J'ouvre un projet dans Overide et je clique « Lancer en terminal » : Claude Code doit démarrer dans ce projet. Attends que je te confirme.

Pour finir, fais-moi un résumé court : ce qui est installé (avec les versions), ce qu'il me reste à faire, et où retrouver Overide. Si une étape bloque, dis-moi exactement laquelle, avec le message d'erreur, pour que je l'envoie à la personne qui m'a invité, avec la version d'Overide affichée en bas à gauche de sa fenêtre.
````

## Ce qu'il te faut

- **Claude Code**, installé et connecté à ton propre compte Claude : [guide d'installation](https://code.claude.com/docs/en/setup).
- **Ta clé de test**, donnée par la personne qui t'invite.

La clé de test ouvre seulement Overide, et seulement sur ton PC : elle s'y lie à la première ouverture. Elle ne donne accès à aucun compte : tes agents tournent sur ton PC, avec ton compte Claude. Tu changes de PC ? Demande à la personne qui t'a invité de réinitialiser ta clé.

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
