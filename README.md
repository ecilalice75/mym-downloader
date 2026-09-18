# Secret Downloader — télécharger et sauvegarder vos médias MYM.fans

**Sauvegardez les médias MYM.fans auxquels vous avez accès** dans un dossier
organisé, sur votre propre ordinateur : publications, pièces jointes des
conversations, galeries privées et contenus à la demande que vous avez achetés
— images et vidéos, en une seule fois, avec un bilan de ce qui a été récupéré
et de ce qui ne l'a pas été.

Application Windows, et version web sans installation.

[**Télécharger pour Windows**](https://github.com/ecilalice75/secret-downloader-releases/releases/latest/download/SecretDownloader-setup.exe)
· [Guide d'installation](https://github.com/ecilalice75/secret-downloader-releases)
· [Version web](https://secret.fileswap.app/)

![Secret Downloader — la page de sauvegarde MYM.fans et le lien vers l'application Windows](apercu-web.png)

*(English version below.)*

---

## Ce qu'il fait

- **Couvre tout le créateur**, et pas une page à la fois : publications,
  conversations, galeries privées et contenus à la demande achetés.
- **Images et vidéos**, en une seule passe. Les vidéos sont recomposées à
  partir de leurs segments avec FFmpeg, embarqué dans l'application.
- **Rangé sur le disque** : un dossier par créateur, des noms de fichiers
  stables, dans le répertoire que vous choisissez.
- **Ne retélécharge jamais un fichier déjà là.** Relancez le mois suivant,
  seuls les nouveaux médias sont récupérés.
- **Suivi en direct**, et bilan final : enregistré, déjà présent, non
  récupéré.
- **Résiste à l'expiration de session** : l'application se reconnecte et
  poursuit, au lieu de perdre le téléchargement en cours.

## Installation (Windows)

1. [Téléchargez `SecretDownloader-setup.exe`](https://github.com/ecilalice75/secret-downloader-releases/releases/latest/download/SecretDownloader-setup.exe)
2. Windows affiche deux avertissements, l'installeur n'étant pas signé. Le
   [guide d'installation](https://github.com/ecilalice75/secret-downloader-releases)
   nomme les boutons exacts, pour Edge, Chrome et Firefox.
3. Au premier lancement, l'application récupère les composants de navigation
   dont elle a besoin (~300 Mo, une seule fois). Rien d'autre à configurer.

**Prérequis :** Windows 10 ou 11 en 64 bits · environ 900 Mo d'espace libre au
premier lancement · votre propre compte MYM.fans.

L'application se met à jour toute seule : l'installeur ne se télécharge qu'une
fois.

## Version web

[secret.fileswap.app](https://secret.fileswap.app/) exécute le même
téléchargement ciblé depuis votre navigateur, sans rien installer. Il livre une
archive ZIP au lieu d'écrire dans un dossier local — pratique pour essayer
l'outil avant de l'installer.

## Comment ça marche

Vous vous connectez avec votre propre compte MYM.fans. L'application parcourt
ensuite le site comme vous le feriez, trouve les médias auxquels vous avez déjà
accès, et écrit les fichiers dans le dossier que vous avez choisi. Pas de compte
partagé, pas de bibliothèque commune, et rien n'est récupéré que votre propre
abonnement n'ouvre déjà.

## Ce qu'il n'est pas

- **Il ne contourne aucun paywall.** Il ne récupère que ce à quoi votre compte
  a déjà accès — ce que vous avez souscrit ou acheté.
- **Il ne rediffuse rien.** Les fichiers vont sur votre disque, nulle part
  ailleurs.
- **Il n'est affilié à MYM.fans** d'aucune manière.

## Aide

Ouvrez une [issue](../../issues), ou rejoignez le
[Discord](https://discord.gg/dcuE4cEnm).

---

# English

# Secret Downloader — MYM.fans downloader & backup tool

Back up the MYM.fans media **you have access to** into an organised folder on
your own computer: posts, chat attachments, private galleries and purchased
on-demand content — images and videos, in one run, with a report of what was
saved and what was not.

Windows application, plus a web version that needs no installation.

[**Download for Windows**](https://github.com/ecilalice75/secret-downloader-releases/releases/latest/download/SecretDownloader-setup.exe)
· [Installation guide](https://github.com/ecilalice75/secret-downloader-releases)
· [Web version](https://secret.fileswap.app/)

## What it does

- **Covers the whole creator**, not one page at a time: posts, conversations,
  private galleries, and on-demand content your account has purchased.
- **Images and videos**, in one pass. Videos are reassembled from their
  segments with FFmpeg, which ships with the application.
- **Organised on disk**: one folder per creator, stable file names, inside the
  folder you choose.
- **Never downloads the same file twice.** Run it again next month and only the
  new media is fetched.
- **Live progress**, and a final report that states what was saved, what was
  already there, and what could not be retrieved.
- **Survives a session expiry**: it logs back in and carries on instead of
  losing the run.

## Download and install (Windows)

1. [Download `SecretDownloader-setup.exe`](https://github.com/ecilalice75/secret-downloader-releases/releases/latest/download/SecretDownloader-setup.exe)
2. Windows shows two warnings, because the installer is not code-signed. The
   [installation guide](https://github.com/ecilalice75/secret-downloader-releases)
   names the exact buttons to click, for Edge, Chrome and Firefox.
3. On first launch the application fetches the browser components it needs
   (~300 MB, once). Nothing else to configure.

**Requirements:** Windows 10 or 11, 64-bit · about 900 MB of free disk space
for the first launch · a MYM.fans account of your own.

The application updates itself; you download the installer only once.

## Web version

[secret.fileswap.app](https://secret.fileswap.app/) runs the same targeted
download in your browser, with no installation. It delivers a ZIP archive
instead of writing into a local folder — useful to try the tool before
installing it.

## How it works

You sign in with your own MYM.fans account. The application then browses the
site the way you would, finds the media you already have access to, and writes
the files to the folder you picked. There is no shared account, no pooled
library, and nothing is fetched that your own subscription does not already
open.

## What it is not

- **It does not bypass paywalls.** It retrieves only what your account already
  has access to — content you subscribed to or purchased.
- **It does not redistribute anything.** The files go to your disk and nowhere
  else.
- **It is not affiliated with MYM.fans** in any way.

## Support

Open an [issue](../../issues), or join the
[Discord](https://discord.gg/dcuE4cEnm).
