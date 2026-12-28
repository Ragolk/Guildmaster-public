# Guildmaster

[English version](README.md)

**Vous ne jouez pas le héros. Vous dirigez la guilde.**

![Le launcher de Guildmaster](images/launcher-fr.png)

Guildmaster fait tourner sur votre PC un monde privé de World of Warcraft 3.3.5a. Des bots y vivent : ils montent de niveau, récoltent,
font des donjons et meurent parfois, même pendant que vous dormez. Vous les recrutez dans votre guilde, vous les équipez et vous
décidez qui va où, depuis une application sur votre PC ou votre téléphone. Vous pouvez aussi vous connecter au jeu et combattre avec eux.

**[Télécharger pour Windows](https://github.com/Ragolk/Guildmaster-public/releases/latest)** · **[Site](https://guildmaster-game.pages.dev)** · **[Discord](https://discord.gg/tGQMVByaH7)**

> Projet de fans gratuit et non officiel, sans lien avec Blizzard Entertainment.
> Il vous faut votre propre client World of Warcraft 3.3.5a. Aucun n'est fourni.

**C'est une pré-alpha.** Le jeu change presque chaque jour de notre côté, et des choses vont casser. Sauvegardez votre monde, et lisez
d'abord les [défauts connus](KNOWN-ISSUES.fr.md).

## Ce que vous faites

- **Donner vos ordres depuis une application**, en français ou en anglais, sur PC ou téléphone.
- **Envoyer des escouades** chasser, récolter et faire des donjons en votre absence.
- **Fabriquer et échanger.** Tout ce que possède votre guilde est gagné dans le monde.
- **Suivre une campagne**, acheter des comptoirs, échanger des membres entre tavernes.
- **Explorer.** Personne ne vous prévient de l'élite qui rôde dans cette vallée.
- **Jouer vos propres personnages** si vous le souhaitez. À la déconnexion, l'IA prend le relais.

Vous choisissez le mode de mort à la création du monde. En hardcore, un membre tombé peut être relevé pendant quelques minutes.
Ensuite, sa mort est définitive.

## Ce qu'il vous faut

| | |
|---|---|
| Système | Windows 10 ou 11, 64 bits (essayé sur Windows 11) |
| Jeu | Votre propre client World of Warcraft 3.3.5a (version 12340), français ou anglais |
| Disque | 12 Go libres, plus la place de vos sauvegardes |
| Mémoire | 16 Go conseillés |
| Internet | Pour le téléchargement et les mises à jour. Le monde tourne sur votre PC. |

## Installer

1. Téléchargez `Guildmaster-Setup-<version>.exe` sur la [page des versions](https://github.com/Ragolk/Guildmaster-public/releases/latest).
2. Vérifiez le fichier (voir plus bas), puis lancez-le.
3. Dans le launcher, choisissez votre dossier WoW, votre compte, le nom de votre guilde, votre faction et votre peuple.
4. Attendez la création du monde. Elle a pris 36 minutes sur notre PC d'essai, et n'a lieu qu'une fois.
5. Cliquez sur **Jouer**.

Un guide illustré, étape par étape, est joint à chaque version.

**Windows vous avertit ?** L'installeur n'est pas signé, Windows peut donc afficher « Windows a protégé votre ordinateur ». Vérifiez
d'abord le fichier : sa somme SHA-256 est écrite sur la page de la version, et cette commande affiche la vôtre :

```
certutil -hashfile Guildmaster-Setup-<version>.exe SHA256
```

Si les deux sont identiques, cliquez sur « Informations complémentaires », puis « Exécuter quand même ». Sinon, supprimez le fichier.

## Depuis votre téléphone, partout

Sur votre Wi-Fi, scannez le QR code affiché par le launcher. Hors de chez vous, [Tailscale](https://tailscale.com) (gratuit pour un
usage personnel) relie votre téléphone à votre PC, tant que ce PC est allumé. N'ouvrez jamais le serveur directement sur Internet.

## Nous aider

Défauts et idées : [Discord](https://discord.gg/tGQMVByaH7) ou [Issues](https://github.com/Ragolk/Guildmaster-public/issues). Le launcher
a un bouton « Signaler un bug » qui prépare un fichier pour vous. Rien n'est envoyé si vous ne l'envoyez pas.

## Code source et licences

Le serveur de jeu (AzerothCore, mod-playerbots et d'autres modules, modifiés pour Guildmaster) et le code propre de Guildmaster sont des
logiciels libres. Les sources complètes de chaque version y sont jointes. Voir [LICENSE](LICENSE),
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) et [AVERTISSEMENT.fr.md](AVERTISSEMENT.fr.md).

Merci à AzerothCore, à mod-playerbots, et à jrad pour mod-dungeon-clear. Liste complète : [CREDITS.md](CREDITS.md).

World of Warcraft, Warcraft et Blizzard Entertainment sont des marques ou des marques déposées de Blizzard Entertainment, Inc.
