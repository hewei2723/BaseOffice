# BaseOffice

[English](../README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · **Français** · [العربية](README.ar.md)

[Site officiel](https://office.lttac.cn/en/) · [Versions](https://github.com/hewei2723/BaseOffice/releases) · [Suivi des problèmes](https://github.com/hewei2723/BaseOffice/issues)

BaseOffice est une application de lecture et d’édition de documents pour Android et HarmonyOS. Elle ouvre les documents Office, les PDF, les livres numériques, les fichiers Markdown et le code source. Le traitement des fichiers sur l’appareil permet de lire, de rechercher et de surligner du texte hors ligne. Les outils d’édition prennent en charge les paragraphes Word, les feuilles de calcul, le texte brut et le Markdown.

BaseOffice lit directement les anciens formats binaires d’Office (DOC, XLS et PPT) et restitue la mise en page des documents, des feuilles de calcul et des diapositives. L’ouverture de ces fichiers ne nécessite ni conversion préalable ni installation de Microsoft Office ou de WPS Office.

Ce dépôt regroupe les fichiers d’installation, les notes de version et le suivi des problèmes. BaseOffice est une application gratuite, sans publicité, dont le code source est privé. La lecture de fichiers locaux ne nécessite aucun compte.

## Aperçu de l’interface

| Accueil | Fichiers | Excel |
| :---: | :---: | :---: |
| [![Liste des documents récemment ouverts](../media/appgallery/en/01-home.png)](../media/appgallery/en/01-home.png) | [![Organisation des fichiers et des dossiers](../media/appgallery/en/02-files.png)](../media/appgallery/en/02-files.png) | [![Feuille de calcul présentant un itinéraire de randonnée](../media/appgallery/en/03-office.png)](../media/appgallery/en/03-office.png) |

| Livres numériques | Surlignage et notes | Code source |
| :---: | :---: | :---: |
| [![Lecture d’un livre au format EPUB](../media/appgallery/en/04-reading.png)](../media/appgallery/en/04-reading.png) | [![Menu d’annotation du texte sélectionné](../media/appgallery/en/05-notes.png)](../media/appgallery/en/05-notes.png) | [![Affichage du code avec coloration syntaxique](../media/appgallery/en/06-text.png)](../media/appgallery/en/06-text.png) |

## Installation

| Plateforme | Version minimale | Téléchargement |
| --- | --- | --- |
| Android | Android 5.0 | [APK du site officiel](https://office.lttac.cn/en/) |
| Android | Android 7.0 | [Google Play](https://play.google.com/store/apps/details?id=cn.lttac.office) |
| HarmonyOS | HarmonyOS 5.0 | [Huawei AppGallery](https://appgallery.huawei.com/app/detail?id=cn.lttac.office) |

L’identifiant de l’application Android est `cn.lttac.office`. Le fichier APK du site officiel pèse environ 4 Mo.

## Compatibilité avec les anciens formats Office

BaseOffice lit les styles de texte, la position des images et la structure des tableaux enregistrés dans le fichier pour restituer la mise en page d’origine.

| Format | Affichage | Édition et enregistrement |
| --- | --- | --- |
| Word (`.doc`) | La vue par page conserve les styles des paragraphes, les illustrations, les tableaux et les sauts de page. | Après modification, le document est enregistré dans un nouveau fichier `.docx`. |
| Excel (`.xls`) | La grille conserve les lignes, les colonnes, la mise en forme des cellules et la répartition des données entre les feuilles. | Le classeur modifié est enregistré dans un nouveau fichier `.xlsx`. |
| PowerPoint (`.ppt`) | Les textes et les images conservent leur position relative sur chaque diapositive. | Aperçu et diaporama uniquement. |

Dans un document Word, la barre d’outils supérieure permet de passer de la mise en page d’origine au mode lecture, qui adapte les lignes à la largeur de l’écran. Dans Excel, la vue par fiches associe chaque valeur d’une ligne à son en-tête de colonne. La grille permet de comparer plusieurs lignes.

## Formats et fonctionnalités

| Type | Extensions | Fonctionnalités |
| --- | --- | --- |
| Word | `.doc`, `.docx` | Mise en page d’origine, mode lecture, navigation par titres, recherche et modification des paragraphes |
| Excel et texte délimité | `.xls`, `.xlsx`, `.xlsm`, `.csv`, `.tsv` | Feuilles multiples, tri, filtres, modification des cellules, des lignes et des colonnes. XLSM en lecture seule. |
| PowerPoint | `.ppt`, `.pptx` | Miniatures, zoom, diaporama en plein écran et animations par étapes |
| PDF | `.pdf` | Navigation par signets, recherche en texte intégral, sélection, copie et surlignage |
| Livres numériques | `.epub`, `.mobi`, `.prc`, `.azw`, `.azw3` | Sommaire, illustrations, notes de bas de page, recherche et mémorisation de la position de lecture |
| Fichiers d’aide | `.chm` | Sommaire, texte, images et recherche en texte intégral |
| Texte brut et Markdown | `.txt`, `.md`, `.log` | Édition, détection des chapitres dans les fichiers TXT, affichage des tableaux, formules et images locales en Markdown |
| Code source et configuration | `.py`, `.js`, `.kt`, `.json`, `.xml`, `.ini`, `.yaml` | Coloration syntaxique, numéros de ligne et édition de texte |
| Images vectorielles | `.svg` | Affichage hors ligne, zoom et choix de l’arrière-plan |

### Précisions sur la compatibilité

- Pour les formules Excel, BaseOffice affiche les résultats enregistrés dans le fichier sans les recalculer.
- Le diaporama PowerPoint simplifie certaines transitions complexes. La lecture des contenus audio et vidéo intégrés n’est pas prise en charge.
- La recherche et la copie dans un PDF nécessitent une couche de texte. Les documents numérisés sous forme d’images nécessitent une reconnaissance optique de caractères (OCR) préalable.
- Les fichiers Word, Excel, PowerPoint et PDF protégés par mot de passe s’ouvrent en lecture seule après saisie du mot de passe.

## Gestion des fichiers et traitement local

Les fichiers s’ouvrent depuis le sélecteur de fichiers du système ou via le menu « Ouvrir avec » du gestionnaire de fichiers, du client de messagerie ou de l’application de discussion. L’accueil classe les documents par date de consultation, dossier et type. La recherche porte sur les noms de fichiers et leur contenu.

L’analyse, la mise en page et la recherche s’effectuent sur l’appareil. BaseOffice n’envoie aucun document à un serveur pour le traiter. La recherche de mises à jour et les opérations sur un dépôt Git distant (clone, pull et push) nécessitent une connexion réseau. [Politique de confidentialité](https://liteoffice.hewei2723.workers.dev/)

## Signalements et suggestions

Utilisez [GitHub Issues](https://github.com/hewei2723/BaseOffice/issues) pour signaler un problème ou proposer une fonctionnalité. En cas de problème de compatibilité, précisez le modèle de l’appareil, les versions du système et de l’application, le format du fichier, les étapes de reproduction et les résultats attendu et observé. Pour une erreur de mise en page, indiquez la page, la feuille ou la cellule concernée. Retirez les données sensibles des captures d’écran et des fichiers joints.
