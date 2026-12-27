<div align="center">

# WindHawk Mods

**Collection personnelle de mods C++ natifs Windhawk pour le bureau, le menu Démarrer et l'Explorateur Windows**

<sub>Zéro démon en arrière-plan · Hooks natifs shell · Masquage d'icônes · Menu Démarrer acrylique · Collage d'images en PNG</sub>

<p>
  <a href="./README.md">简体中文</a>
  &nbsp;·&nbsp;
  <a href="./README.en.md">English</a>
  &nbsp;·&nbsp;
  <a href="./README.ja.md">日本語</a>
  &nbsp;·&nbsp;
  <strong>Français</strong>
</p>

<p>
  <a href="#vue-densemble">Vue d'ensemble</a>
  &nbsp;·&nbsp;
  <a href="#détails-des-mods">Détails</a>
  &nbsp;·&nbsp;
  <a href="#installation">Installation</a>
  &nbsp;·&nbsp;
  <a href="#précautions">Précautions</a>
  &nbsp;·&nbsp;
  <a href="#crédits--licences">Licences</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Mods-3-1267b5?style=flat-square" alt="Mods: 3">
  <img src="https://img.shields.io/badge/Language-C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Platform-Windows%2011%20x64-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 11 x64">
  <img src="https://img.shields.io/badge/Runtime-Windhawk-1f6feb?style=flat-square" alt="Windhawk">
</p>

</div>

---

## Présentation

Une sélection de mods C++ natifs pour [Windhawk](https://windhawk.net/) destinés à peaufiner les interactions quotidiennes du bureau Windows, du menu Démarrer et de l'Explorateur de fichiers, sans aucun exécutable résident supplémentaire.

---

## Vue d'ensemble

| Mod | Source &amp; Version | Processus cible(s) | Résumé |
| :--- | :--- | :--- | :--- |
| **ZenDesktop : Bascule d'icônes** | [`zen-desktop-toggle-icons.cpp`](./zen-desktop-toggle-icons.cpp) (`v3.4.0`) | `explorer.exe` | Double-clic sur zone vide, masquage auto après 3–60 s d'inactivité, pause plein écran |
| **ZenDesktop : Menu Démarrer Acrylique** | [`zen-startmenu-acrylic.cpp`](./zen-startmenu-acrylic.cpp) (`v3.4.0`) | `StartMenuExperienceHost.exe`<br>`SearchHost.exe` / `SearchApp.exe` | Thèmes verre dépoli / liquid-glass pour Windows 11 avec presets de flou et teintes |
| **Collage d'images dans l'Explorateur** | [`paste_image_explorer_mod.cpp`](./paste_image_explorer_mod.cpp) (`v1.0.0`) | `explorer.exe` | `Ctrl+V` ou Coller enregistre directement les images du presse-papiers en `.png` horodaté |

---

## Détails des mods

### 1. ZenDesktop : Bascule et masquage auto des icônes du bureau

- Détection native des clics sur zone vide sans perturber le double-clic normal sur fichiers et raccourcis.
- Détection d'inactivité système (`GetLastInputInfo()`) de 3 à 60 s avec restauration automatique (respectant les icônes masquées manuellement).
- Ré-attachement automatique après redémarrage d'Explorer ou changement d'écran ; pause en présence de fenêtres plein écran.

### 2. ZenDesktop : Menu Démarrer Acrylique

- Applique des styles acryliques et verre dépoli configurables au menu Démarrer Windows 11 (presets clair, sombre, bleu, cyan et liquid-glass), basés sur Start Menu Styler de m417z.

### 3. Collage d'images du presse-papiers dans l'Explorateur

- Reconnaît les formats PNG, DIB et bitmap et crée directement un fichier horodaté (ex. `PastedImage_20261023_142530.png`) via `Ctrl + V` ou le menu contextuel Coller.

---

## Installation

1. Installez et ouvrez [Windhawk](https://windhawk.net/).
2. Créez un nouveau mod (**Create a new mod**).
3. Collez le contenu intégral du fichier `.cpp` souhaité, sauvegardez et compilez.
4. Vérifiez les options puis activez le mod.

---

## Précautions

> [!WARNING]
> Il s'agit de **mods natifs par injection de processus**. Un bogue ou une mise à jour interne du shell Windows peut redémarrer ou déstabiliser Explorer, le menu Démarrer ou la Recherche.

- Testez un mod à la fois en gardant Windhawk accessible pour le désactiver si besoin.
- Vérifiez le dossier actif avant de coller une capture sensible via le mod presse-papiers.

---

## Crédits & Licences

- [Windhawk](https://windhawk.net/) : créé par m417z / Ramen Software.
- [`zen-desktop-toggle-icons.cpp`](./zen-desktop-toggle-icons.cpp) : inspiré des travaux de [Lanbo](https://github.com/Liset999) et m417z.
- [`zen-startmenu-acrylic.cpp`](./zen-startmenu-acrylic.cpp) : publié sous **GNU General Public License v3.0 (GPL-3.0)** tel qu'indiqué en en-tête.
- Aucune licence globale de dépôt n'est déclarée : consultez les en-têtes individuels avant toute redistribution.
