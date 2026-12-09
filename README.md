# Assainissement documentaire

Outil de tri de documents personnels qui tourne entièrement sur l'ordinateur de l'utilisateur. Aucun fichier n'est envoyé sur internet, aucune installation n'est nécessaire.

## Ce qu'il fait

1. Il reçoit un lot de documents (PDF, Word, Excel, PowerPoint, 50 Mo au plus par fichier), fichier par fichier ou dossier entier.
2. Il repère les doublons avérés et n'en garde qu'un exemplaire :
   - fichiers strictement identiques, par empreinte SHA-256 ;
   - fichiers au contenu quasi identique (même texte enregistré sous un autre format ou une autre mise en page), par comparaison du texte avec un seuil réglable, 92 % par défaut.
   Les versions proches mais différentes (un bail et son projet, deux bulletins de salaire de mois différents) sont gardées toutes les deux et signalées « à vérifier ».
3. Il propose une arborescence de dossiers adaptée à la situation de l'utilisateur : particulier ou foyer, famille avec enfants, étudiant, indépendant, retraité, ou classement déduit des titres des documents. Seuls les dossiers qui reçoivent au moins un document sont proposés.
4. L'utilisateur corrige le dossier d'un document, choisit l'exemplaire à garder, modifie les dossiers et leurs mots-clés.
5. Il exporte un ZIP rangé, avec les doublons écartés dans un dossier à part et un rapport CSV. Les fichiers d'origine ne sont ni déplacés ni supprimés.

## Utilisation

Télécharger le dépôt (bouton Code puis Download ZIP), le décompresser, puis ouvrir `index.html` dans Chrome, Edge ou Firefox. Garder le dossier `vendor` à côté de `index.html`.

## Limites connues

- Les PDF scannés (images sans texte) et les anciens formats `.doc`, `.xls`, `.ppt` ne sont comparés qu'à l'identique : leur texte n'est pas lu. La reconnaissance de texte (OCR) locale est la prochaine étape.
- Le texte commun à une grande partie du lot (mentions légales d'un même fournisseur, gabarit commun) est ignoré pour juger un doublon, afin de ne pas confondre deux factures de mois différents.
- Pensé pour quelques centaines à quelques milliers de documents par lot.

## Bibliothèques embarquées

- [JSZip](https://stuk.github.io/jszip/) 3.10, licence MIT ou GPLv3 (`vendor/LICENSE-jszip.md`).
- [pdf.js](https://mozilla.github.io/pdf.js/) 3.11.174, licence Apache 2.0 (`vendor/LICENSE-pdfjs`).
