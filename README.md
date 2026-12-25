<p align="center"><img src="images/banniere.webp" width="100%" alt="Albavard : parle, j'écris. Un albatros marin en pixel art tend un micro devant la mer."></p>

<h1 align="center">Albavard</h1>

<p align="center"><b>Français</b> | <a href="README.en.md">English</a></p>

<p align="center">Tu gardes deux touches enfoncées, tu parles, tu relâches : le texte s'écrit là où se trouve ton curseur, dans toutes tes applis.<br>Gratuit, sans compte, et ta voix reste sur ton ordinateur.</p>

## Télécharger

| | Windows | Mac |
|---|---|---|
| **Fichier** | [**Télécharger**](https://github.com/houzefash-blip/albavard-app/releases/download/v1.6.0/Albavard-Installation.exe)<br>Version 1.6.0, 18 Mo | [**Télécharger**](https://github.com/houzefash-blip/albavard-app/releases/download/v1.6.0/Albavard.dmg)<br>Version 1.6.0, 20 Mo |
| **Il te faut** | Windows 10 ou 11, 64 bits | Puce Apple (M1 ou plus récent), macOS 14 minimum |
| **Place libre** | 2 Go | 2 Go |
| **Dicter** | <kbd>Ctrl</kbd> + <kbd>Windows</kbd> maintenues | <kbd>Ctrl</kbd> + <kbd>Commande</kbd> maintenues |
| **Appeler le bosseur** | <kbd>Windows</kbd> + <kbd>Alt</kbd>, un petit appui | <kbd>Option</kbd> + <kbd>Commande</kbd>, un petit appui |

Au premier lancement, Albavard télécharge sa voix (516 Mo). Ensuite, la dictée marche sans Internet.

## Ce qu'il fait

<table>
<tr>
<td width="50%"><img src="images/dictee.gif" width="100%" alt="L'albatros marin danse avec son micro"></td>
<td width="50%"><img src="images/bosseur.gif" width="100%" alt="L'albatros bosseur tape avec un marteau"></td>
</tr>
<tr>
<td valign="top"><b>Il écrit ce que tu dis.</b><br>Il enlève les « euh » et les mots répétés, écrit les nombres en chiffres et apprend les noms que tu lui donnes.</td>
<td valign="top"><b>Il agit quand tu le demandes.</b><br>« Lance YouTube », « minuteur de dix minutes », « range mon bureau ». Il prépare tes mails et tes messages, mais c'est toi qui les envoies. Il ne paie jamais rien.</td>
</tr>
</table>

<p align="center"><img src="images/accueil.png" width="80%" alt="La fenêtre d'accueil d'Albavard"></p>

## Installer

<details>
<summary><b>Sur Windows</b></summary>

1. Ouvre `Albavard-Installation.exe`. Si ton navigateur hésite à le télécharger, choisis « Conserver ».
2. Windows affiche « Windows a protégé votre ordinateur » : l'appli n'a pas la signature payante qu'il attend. Clique sur « Informations complémentaires », puis sur « Exécuter quand même ».
3. Choisis Français ou English dans la petite fenêtre, puis « OK ». Clique ensuite sur « Installer », puis sur « Terminer ».
4. Donne ton prénom et ton nom, teste ton micro, et laisse-lui le temps de télécharger sa voix.

Pas de bouton « Exécuter quand même » ? Le « Contrôle intelligent des applications » est allumé sur ton PC. Il refuse les applis sans signature payante, et Albavard ne pourra pas s'y installer.

</details>

<details>
<summary><b>Sur Mac</b></summary>

1. Ouvre `Albavard.dmg` et glisse l'albatros dans Applications.
2. Ouvre Albavard. Ton Mac refuse la première fois : l'appli n'a pas l'accord payant d'Apple. Clique sur « Terminé », pas sur « Placer dans la corbeille ».
3. Dans Réglages Système, « Confidentialité et sécurité », tout en bas, clique sur « Ouvrir quand même », puis donne le mot de passe de ton Mac.
4. Albavard s'ouvre : clique sur « Français » ou « English ».
5. Autorise le micro, puis l'accessibilité, qui sert à voir les deux touches et à écrire à ta place.
6. Depuis macOS 27.3, l'accessibilité se règle dans la page « Ignorer les protections du système et des apps » : clique sur « + », choisis Albavard, puis « Ignorer les protections du système », et accepte les avertissements.

</details>

## Ta voix et tes données

Ta voix est transcrite sur ton ordinateur et n'est envoyée à personne. Pas de mesure d'usage, pas de rapport d'erreur.

Albavard contacte lui-même trois sites, qui voient ton adresse IP comme pour toute visite :

| Site | Quand | Ce qu'il reçoit |
|---|---|---|
| GitHub | Une fois, au premier lancement | Rien : Albavard y télécharge sa voix |
| YouTube | Quand tu demandes une vidéo ou une musique | Les mots cherchés |
| Open-Meteo | Quand tu demandes la météo | La ville que tu as donnée |

Le reste s'ouvre dans ton navigateur ou tes applis, avec tes comptes : Google, Maps, Claude, ChatGPT, WhatsApp, mail ou agenda reçoivent alors les mots que tu as dits, ou le texte que tu as sélectionné si tu demandes de le chercher, de le traduire ou de le corriger.

Tes réglages, tes mots, tes notes, tes rappels et l'historique de tes dictées restent sur ton ordinateur. Tu peux couper l'historique ; sur Windows, il est chiffré. Le son de ta voix n'est jamais gardé. Sur certains PC Windows, Albavard réveille le micro environ une seconde au démarrage et à ton retour, pour ne pas rater ton premier mot. Ce son est jeté aussitôt.

## Conditions et licences

Projet personnel et gratuit, fourni tel quel, sans garantie. Ce dépôt contient les installateurs, pas le code de l'appli.

Albavard s'appuie sur [Cohere Transcribe 2 Nano](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models) et sherpa-onnx (Apache 2.0), ONNX Runtime et Silero VAD (MIT), [Slint](https://slint.dev), la police Schibsted Grotesk (OFL 1.1), les icônes [Phosphor](https://phosphoricons.com) (MIT) et wordfreq (CC BY-SA 4.0). Les prévisions viennent d'[Open-Meteo](https://open-meteo.com) (CC BY 4.0). La liste complète est dans l'appli.

Windows est une marque de Microsoft. Mac et macOS sont des marques d'Apple. Albavard n'est ni affilié à ces entreprises, ni approuvé par elles.

<p align="center">Les nouvelles versions sont annoncées sur X : <a href="https://x.com/HOUZEFA_sh">@HOUZEFA_sh</a></p>
