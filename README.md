# Modèle de CV français en LaTeX

[![CI](https://github.com/CSliveR/french-latex-cv-template/actions/workflows/ci.yml/badge.svg)](https://github.com/CSliveR/french-latex-cv-template/actions/workflows/ci.yml)
![GitHub Release](https://img.shields.io/github/v/release/CSliveR/french-latex-cv-template)
![GitHub License](https://img.shields.io/github/license/CSliveR/french-latex-cv-template)

## Description

Ce dépôt fournit un modèle de CV écrit en
[**LaTeX**](https://fr.wikipedia.org/wiki/LaTeX) adapté aux standards du marché
français. Calibré sur **une page A4**, il intègre les règles typographiques
françaises, un emplacement pour une photo de profil et un autre emplacement pour
un QR code, tout en conservant une structure claire et compatible avec les
logiciels de recrutement
[**ATS**](https://www.francetravail.fr/candidat/vos-recherches/preparer-votre-candidature/cv-lettre-de-motivation-e-mail/logiciels-de-recrutement-ats-ada.html).

![Aperçu du modèle de CV LaTeX](docs/assets/cv-template.jpg)

## Comment utiliser ce modèle ?

Il y a **trois façons** d'utiliser ce modèle pour réaliser votre CV, de la plus
simple (sans rien installer) à la plus complète (en local).

### Option 1 : En ligne avec Overleaf (recommandé pour débuter)

1. Cliquez sur le bouton bleu **`<> Code`** en haut de cette page GitHub, puis
   sur **`Download ZIP`**.
2. Créez un compte gratuit sur [Overleaf](https://www.overleaf.com/).
3. Cliquez sur **`New Project`** → **`Upload Project`**, puis sélectionnez le
   fichier `.zip` téléchargé.
4. Ouvrez `cv.tex` à gauche, remplacez les textes entre chevrons `< ... >` par
   vos informations, et cliquez sur **`Recompile`** pour voir le rendu et
   télécharger votre PDF.

### Option 2 : En local sur votre ordinateur avec VSCode et une distribution LaTeX

1. **Installez Visual Studio Code et l'extension LaTeX Workshop :**
   - **Windows** — depuis la
     [page officielle VS Code](https://code.visualstudio.com/download) ou via
     `winget` préinstallé sur Windows 11 et Windows 10 récent :

     ```powershell
     winget install -e --id Microsoft.VisualStudioCode
     ```

   - **macOS** — depuis la
     [page officielle VS Code](https://code.visualstudio.com/download) ou via
     [Homebrew](https://brew.sh/) :

     ```bash
     brew install --cask visual-studio-code
     ```

   - **Linux (Ubuntu/Debian)** — téléchargez le paquet `.deb` depuis la
     [page officielle VS Code](https://code.visualstudio.com/download) puis
     installez-le via `apt` :

     ```bash
     sudo apt update && sudo apt install ./code_*.deb
     ```

   - Installez ensuite l'extension
     **[LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)**
     depuis l'onglet Extensions de VS Code (`Ctrl+Shift+X` sur Windows/Linux ou
     `Cmd+Shift+X` sur macOS) ou directement en ligne de commande :

     ```bash
     code --install-extension James-Yu.latex-workshop
     ```

2. **Installez une distribution LaTeX :**
   - **Windows** — depuis la
     [page de téléchargement MiKTeX](https://miktex.org/download) ou via
     `winget` ainsi que [Strawberry Perl](https://strawberryperl.com/) (requis
     sur Windows par l'outil `latexmk` utilisé par VS Code) :

     ```powershell
     winget install -e --id MiKTeX.MiKTeX
     winget install -e --id StrawberryPerl.StrawberryPerl
     ```

   - **macOS** — depuis la [page officielle MacTeX](https://tug.org/mactex/) ou
     via [Homebrew](https://brew.sh/) :

     ```bash
     brew install --cask mactex
     ```

   - **Linux (Ubuntu/Debian)** — depuis la
     [documentation officielle TeX Live](https://tug.org/texlive/) ou via `apt`
     :

     ```bash
     sudo apt update && sudo apt install -y texlive-full
     ```

3. **Clonez ce dépôt :**
   - **Via HTTPS :**

     ```bash
     git clone https://github.com/CSliveR/french-latex-cv-template.git
     cd french-latex-cv-template
     ```

   - **Via SSH :**

     ```bash
     git clone git@github.com:CSliveR/french-latex-cv-template.git
     cd french-latex-cv-template
     ```

4. **Compilez le fichier :** Avec l'extension LaTeX Workshop sur VS Code
   (compilation automatique à la sauvegarde), ou directement en ligne de
   commande :

   ```bash
   pdflatex cv.tex
   ```

### Option 3 : Directement sur GitHub sans installation locale

1. Cliquez sur **`Fork`** en haut à droite de ce dépôt pour créer votre propre
   copie.
2. Modifiez le fichier `cv.tex` et remplacez `assets/photo.jpg`.
3. Récupérez votre fichier `cv.pdf` compilé :
   - **Via l'onglet `Actions` :** ouvrez la dernière exécution du workflow
     **CI**, puis téléchargez l'artefact **`PDF`**.
   - **Via l'onglet `Releases` (recommandé pour versionner votre CV) :** créez
     et poussez un tag de version (`v*.*.*`, par exemple `v1.0.0`). Le workflow
     publiera automatiquement `cv.pdf` dans une nouvelle release.

---

## Comment personnaliser ce modèle ?

Ouvrez `cv.tex` et adaptez les éléments suivants :

| Élément               | Où le trouver dans `cv.tex` ?       | Comment le modifier ?                                                                                                                                                          |
| :-------------------- | :---------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Couleurs du thème** | En haut du fichier (`\definecolor`) | Modifiez les valeurs RGB de `principal` (titres, bordures) et `secondaire` (couleur de fond des encadrés).                                                                     |
| **Photo de profil**   | Dossier `assets/photo.jpg`          | Remplacez le fichier `assets/photo.jpg` par votre photo (format portrait recommandé : ratio `3:4`, ex. `450×600 px`), ou masquez-la en suivant les commentaires dans `cv.tex`. |
| **QR Code**           | Bloc `\qrcode` dans l'en-tête       | Remplacez l'URL par le lien de votre choix (par exemple votre profil LinkedIn, votre GitHub ou votre portfolio), ou masquez-le en suivant les commentaires dans `cv.tex`.      |
| **Vos informations**  | Tout au long du fichier (`< ... >`) | Remplacez chaque balise `< ... >` par vos propres contenus (titre, formations, expériences, compétences, contacts, etc.).                                                      |

> **Information :** Ce modèle est calibré pour tenir sur **une seule page**.
> Vous pouvez librement ajouter ou supprimer des sections selon votre profil. En
> cas de débordement sur une deuxième page, réduisez légèrement la longueur de
> vos descriptions ou ajustez les espacements verticaux pour conserver un format
> compact. Toutefois, un CV sur plusieurs pages reste tout à fait possible selon
> vos besoins.

## Ressources et documentation LaTeX

- **[Options de la classe document (`\documentclass`)](https://texblog.org/2013/02/13/latex-documentclass-options-illustrated/)**
- **[Accents et typographie française (`inputenc`, `fontenc` et `babel`)](https://www.overleaf.com/learn/latex/French)**
- **[Marges et dimensions de la page (`geometry`)](https://www.overleaf.com/learn/latex/Page_size_and_margins)**
- **[Sauts de ligne et espaces en LaTeX](https://www.overleaf.com/learn/latex/Line_breaks_and_blank_spaces)**
- **[Police sans empattement (`helvet` et `\sfdefault`, section 3.4)](https://distrib-coffee.ipsl.jussieu.fr/pub/mirrors/ctan/macros/latex/required/psnfss/psnfss2e.pdf)**
- **[Désactivation de la numérotation automatique des sections (`secnumdepth`)](https://tex.stackexchange.com/questions/297265/remove-sections-numbering)**
- **[Retrait et espacement entre les paragraphes (`\parindent` et `\parskip`)](https://www.overleaf.com/learn/latex/Articles/How_to_change_paragraph_spacing_in_LaTeX#The_fundamentals:_parameter_commands_and_examples)**
- **[Interligne du document (`setspace` et `\setstretch`)](https://www.overleaf.com/learn/latex/Articles/How_to_change_paragraph_spacing_in_LaTeX#Using_the_\setstretch_command)**
- **[Couleurs personnalisées (`xcolor`, `\definecolor` et `\textcolor`)](https://www.overleaf.com/learn/latex/Using_colors_in_LaTeX)**
- **[Style et espacement des titres (`titlesec`, `\titleformat` et `\titlespacing*`)](https://www.overleaf.com/learn/latex/Sections_and_chapters#titlesec_commands)**
- **[Encadrés personnalisés (`tcolorbox` et `\newtcolorbox`)](https://www.sarmate.net/docs/latex/tcolorbox.php?lang=fr)**
- **[Liens cliquables et adresses web (`hyperref`, `\hypersetup`, `\href` et `\url`)](https://www.overleaf.com/learn/latex/Hyperlinks)**
- **[Suppression de la numérotation en bas de page (`\thispagestyle{empty}`)](https://faq.gutenberg-asso.fr/3_composition/texte/pages/numerotation_des_pages/supprimer_les_numeros_de_pages2.html)**
- **[Mise en page en colonnes (`minipage`)](https://www.mathematex.fr/viewtopic.php?t=3358)**
- **[Insertion et dimensionnement d'images (`graphicx` et `\includegraphics`)](https://fr.overleaf.com/learn/latex/Inserting_Images%23Positioning)**
- **[Génération d'un QR code (`qrcode` et `\qrcode`)](https://tex.stackexchange.com/questions/1429/latex-package-to-generate-qr-codes)**
- **[Liste verticale sans puce (`itemize` avec `label={}`)](https://tex.stackexchange.com/questions/50269/itemize-without-bullets)**
- **[Marges et espacements des listes (`enumitem`)](https://nhigham.com/2019/12/17/lists-in-latex-with-the-enumitem-package/)**
- **[Listes horizontales en ligne (`paralist` et `inparaitem`)](https://texblog.org/2013/02/01/inline-lists-in-latex-using-paralist/)**

## Pour aller plus loin

**[Une ressource qui me semble très complète pour connaitre LaTeX](https://www.cpt.univ-mrs.fr/~masson/latex/)**

## Licence

Ce projet est publié sous la [**licence Creative Commons Zero v1.0 Universal**](LICENSE).
