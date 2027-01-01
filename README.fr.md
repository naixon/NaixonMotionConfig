<img src="docs/images/logo.png" width="96" alt="NaixonMotion Config">

# NaixonMotion Config

**Logiciel gratuit de configuration de la carte CNC NaixonMotion** : réglages de la machine, entrées et sorties, programme d'automate, caméras, mise à jour du firmware.

[English](README.md) · [Télécharger](https://github.com/naixon/NaixonMotionConfig/releases/latest) · [Versions](CHANGELOG.md) · [naixon.com](https://www.naixon.com)

![Réglages de la prise d'origine](docs/images/fr/homing.png)

> Ce logiciel ne fonctionne qu'avec la carte NaixonMotion, qui n'est pas encore en vente. Le **simulateur** intégré permet de le découvrir sans carte. Pour une carte GRBL ou FluidNC, utilisez [grblConfig](https://github.com/naixon/grblConfig).

## Fonctions

| Onglet | Contenu |
|---|---|
| **Machine** | Moteurs, trajectoire, limites, prise d'origine, broche, changement d'outil, axes, manivelle. Chaque réglage a une aide, et souvent un dessin. Import et export dans un fichier. |
| **Outils, Magasin** | Table d'outils ; magasin linéaire ou barillet, avec un script de changement d'outil en Lua exécuté par [NaixonCam](https://github.com/naixon/NaixonCam). |
| **Manivelle** | Axe, codeur et vitesse de la manivelle. |
| **Entrées / sorties** | État en direct, inversion des entrées, commande des sorties à la main. |
| **Automate** | Programme de la carte en Structured Text : éditeur, compilateur, variables en direct, débogueur pas à pas. |
| **PLC Analyser** | Chronogramme des variables de l'automate, export CSV et VCD. |
| **Caméras** | Étalonnage avec une mire imprimée, décalage caméra → broche, lumière, déplacements. |
| **Boutons** | Boutons G-code ou Lua affichés dans NaixonCam. |
| **Réseau** | Adresse IP de la carte. |
| **Firmware** | Versions de la carte et mise à jour par fichier `.nmfw`. |

![Programme d'automate](docs/images/fr/plc.png)

L'interface est en français et en anglais. Les autres langues de la liste ne sont traduites qu'en partie.

## Installation

Windows 64 bits : téléchargez un des deux fichiers de la [dernière version](https://github.com/naixon/NaixonMotionConfig/releases/latest).

| Fichier | Usage |
|---|---|
| **NaixonMotionConfig-Setup-x.y.z.exe** | Installateur |
| **NaixonMotionConfig-x.y.z-portable.exe** | Se lance sans installation |

Le programme n'est pas encore signé, Windows peut afficher un avertissement : vérifiez que le fichier vient bien de cette page, puis **Informations complémentaires → Exécuter quand même**.

## Utilisation

1. Choisissez **TCP** (réseau, adresse `192.168.1.97` au départ) ou **USB**, puis cliquez **Connecter**. Sans carte, cliquez **Simulateur**.
2. Modifiez les réglages : les valeurs changées passent en orange, les valeurs refusées en rouge.
3. **Appliquer** les envoie à la carte ; **Enregistrer en EEPROM** les garde après un redémarrage.

L'adresse IP ne se change que par USB. **Rendre la main** libère la carte pour NaixonCam.

## Sécurité

Un mauvais réglage ou un programme d'automate faux peut faire partir la machine dans le mauvais sens, trop vite, ou activer une sortie. Exportez vos réglages avant de les modifier, faites le premier essai broche arrêtée et sans matière, et gardez un arrêt d'urgence physique à portée de main. Ni ce logiciel ni l'automate de la carte ne remplacent un circuit de sécurité.

## Signaler un problème

Ouvrez une [issue](https://github.com/naixon/NaixonMotionConfig/issues) avec la version du logiciel (**À propos**), celle du firmware (onglet **Firmware**) et ce que vous avez fait.

## Licence

Logiciel gratuit, sources non publiées : voir [LICENSE](LICENSE). Ce dépôt contient la documentation ; le programme est dans les [Releases](https://github.com/naixon/NaixonMotionConfig/releases). Composants tiers : [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md).
