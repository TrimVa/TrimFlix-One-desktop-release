# TrimFlix One — ordinateur (Windows, Mac et Linux)

Vos chaînes, vos films et vos séries sur l'ordinateur, avec les rangées d'accueil et les fiches préparées par votre revendeur.

> **Version bêta.** Les nouveautés arrivent d'abord ici. En cas de souci, utilisez « Signaler un problème » (voir plus bas).

## 1. Télécharger

Ouvrez la **dernière version** : https://github.com/TrimVa/TrimFlix-One-desktop-release/releases

Dans « Assets », prenez le fichier qui correspond à votre ordinateur :

| Ordinateur | Fichier |
|---|---|
| Windows 10 ou 11 (64 bits) | `TrimFlixOne-<version>-windows-x64.msi` |
| Mac avec puce Apple (M1, M2, M3, M4…) | `TrimFlixOne-<version>-macos-arm64.dmg` |
| Mac avec processeur Intel | `TrimFlixOne-<version>-macos-x86_64.dmg` |
| Linux Ubuntu, Debian, Mint… | `TrimFlixOne-<version>-linux-x64.deb` |
| Autre Linux | `TrimFlixOne-<version>-linux-x64.tar.gz` |

## 2. Installer

### Windows

1. Double-cliquez sur le fichier `.msi`.
2. Windows affiche « **Windows a protégé votre ordinateur** » (ou « éditeur inconnu ») : c'est normal, l'app n'a pas de certificat payant.
   Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Suivez l'installation, puis lancez **TrimFlix One** depuis le menu Démarrer.

### Mac

> Votre Mac a une puce Apple ou Intel ? Menu  > **À propos de ce Mac** : « Puce Apple M… » ou « Processeur Intel ».

1. Ouvrez le fichier `.dmg` et faites glisser **TrimFlix One** dans **Applications**.
2. Au premier lancement, macOS refuse d'ouvrir l'app (« développeur non identifié » ou « impossible de vérifier ») : c'est normal, l'app n'a pas de certificat Apple payant.
   Ouvrez **Réglages Système > Confidentialité et sécurité**, descendez jusqu'au message sur TrimFlix One et cliquez sur **Ouvrir quand même**, puis confirmez.
3. Si macOS dit que l'app est « **endommagée** », ouvrez le **Terminal** et tapez, puis relancez l'app :

```
xattr -cr "/Applications/TrimFlix One.app"
```

### Linux (.deb)

Double-cliquez sur le fichier `.deb` (il s'ouvre dans la Logithèque), ou dans un terminal :

```
sudo apt install ./TrimFlixOne-*-linux-x64.deb
```

L'app apparaît dans le menu des applications (rubrique Son et vidéo).

### Linux (.tar.gz)

Décompressez l'archive, puis lancez `bin/TrimFlix One` dans le dossier obtenu. Le lecteur vidéo a besoin de **libmpv** (paquet `libmpv2` ou `mpv-libs` selon votre Linux).

## 3. Activer l'ordinateur

Au premier lancement, l'écran « **Activez cet ordinateur** » affiche l'**identifiant** de votre ordinateur.

1. **Copiez** l'identifiant et envoyez-le à votre revendeur, ou cliquez sur **Activer avec Telegram**, ou **scannez le QR code** avec votre téléphone.
2. Laissez l'écran ouvert : l'app vérifie toute seule. Dès que votre revendeur a activé l'ordinateur, vos chaînes arrivent automatiquement.

Chaque ordinateur compte comme un **nouvel appareil** de votre abonnement. Vous retrouvez l'identifiant dans **Réglages > Identifiant de l'appareil**.

## 4. Ce qui arrive tout seul

Sans rien configurer, votre revendeur vous envoie :
- vos **chaînes et vos abonnements** (Live TV, « Ligne de votre abonnement ») ;
- les **rangées d'accueil**, les **affiches** et les fiches ;
- les **addons** (catalogues, sous-titres), mis à jour en quelques minutes sans redémarrer.

Ce que vous ajoutez vous-même reste à vous : il n'est jamais retiré.

## 5. Synchronisation entre vos appareils

Commencez un film sur la TV ou le téléphone (app **TrimFlix One**), finissez-le sur l'ordinateur.
Réglez-la dans **Réglages > Synchronisation entre appareils** : lectures, vus, Ma liste, paramètres, profils.

## 6. Demander un titre, signaler un problème

- **Demander ce titre** : sur la page des sources d'un film ou d'une série absent de vos playlists, ou dans le menu de son affiche. Choisissez la langue, la qualité, la saison… Vous recevez un message dans l'app quand c'est fait.
- **Signaler un problème** : dans les boutons du lecteur. Choisissez ce qui ne va pas, ajoutez un commentaire si vous voulez. **Votre mot de passe et l'adresse du flux ne sont jamais envoyés.**

Les réponses et les annonces de votre revendeur s'affichent dans l'app.

## 7. Mises à jour

L'app vous propose elle-même les nouvelles versions : acceptez, elle s'installe **par-dessus** l'ancienne (vos réglages sont gardés).
Vous pouvez aussi télécharger la nouvelle version ici et l'installer de la même façon.

## 8. En cas de souci

- **Pas de chaînes** : l'ordinateur n'est pas encore activé. Vérifiez dans **Réglages > Identifiant de l'appareil**, puis contactez votre revendeur.
- **« Cet ordinateur est bloqué »** : contactez votre revendeur.
- **Windows refuse d'installer** : clic droit sur le `.msi` > Propriétés > cochez **Débloquer**, puis relancez.
- **Pas d'image sous Linux (.tar.gz)** : installez libmpv (voir plus haut), ou prenez le `.deb`.
- **Vous avez réinstallé Windows ou changé d'ordinateur** : prévenez votre revendeur, c'est un nouvel appareil.
