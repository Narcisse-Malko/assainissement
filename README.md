# Assainissement documentaire

Outil de tri de documents personnels qui tourne entièrement sur l'ordinateur de l'utilisateur. Aucun fichier n'est envoyé sur internet, aucune installation n'est nécessaire.

## Ce qu'il fait

1. Il reçoit un lot de documents (PDF, Word, Excel, PowerPoint, photos, 50 Mo au plus par fichier), fichier par fichier ou dossier entier. Les fichiers audio (MP3, M4A, WAV, FLAC, OGG…) et vidéo (MP4, MOV, AVI, MKV, WebM…) sont reconnus à leur extension et rangés directement dans les dossiers « Musique » et « Vidéos » ; la visionneuse permet de les écouter ou de les regarder. Leur plafond est de 500 Mo par fichier, puisque leur contenu n'est pas lu.
2. Il repère les doublons avérés et n'en garde qu'un exemplaire :
   - fichiers strictement identiques, par empreinte SHA-256 ;
   - fichiers au contenu quasi identique (même texte enregistré sous un autre format ou une autre mise en page), par comparaison du texte avec un seuil réglable, 92 % par défaut.
   Deux textes presque identiques qui portent chacun leurs propres numéros, dates ou montants (deux certificats, deux échéances) ne sont jamais fusionnés.
   Les versions proches mais différentes (un bail et son projet, deux bulletins de salaire de mois différents) sont gardées toutes les deux et signalées « à vérifier ».
3. Il identifie la nature de chaque document dans un référentiel fermé de 131 natures du quotidien, réparties en une vingtaine de domaines de vie (identité, état civil, famille, justice, études, travail, impôts, banque, logement, énergie, assurances, santé, aides, véhicule, achats, voyages, animaux, retraite, activité indépendante, mais aussi cours et travaux universitaires, livres et articles, musique et vidéos) : carte nationale d'identité, passeport, acte de naissance, diplôme, attestation de réussite, avis d'impôt, bulletin de salaire, bail, facture d'énergie, etc. Chaque nature a ses indices (mots du titre, mentions types, bande lisible des pièces d'identité) et mène à un seul dossier, ce qui garde l'arborescence maîtrisée. Les indices du titre et du haut de la première page pèsent plus que ceux du corps ; les mots courants pèsent moins, ne comptent que sur les premières pages, et ne suffisent pas seuls à imposer une nature ; et une seconde passe tolère les fautes de lecture des scans (lettres mal reconnues, mots collés). Un document sans indice suffisant va dans « À qualifier ». L'utilisateur peut corriger la nature et compléter le référentiel. Aucune IA en ligne n'est utilisée.
4. Il propose une arborescence de dossiers adaptée à la situation de l'utilisateur : particulier ou foyer, famille avec enfants, étudiant, indépendant, retraité, ou classement déduit des titres des documents. Seuls les dossiers qui reçoivent au moins un document sont proposés.
5. Une visionneuse intégrée affiche chaque document (PDF, Word, photo, ou le texte lu pour les autres formats) à côté de sa nature et de son dossier. Le bouton « Passer en revue les documents à qualifier » enchaîne les documents non reconnus pour les arbitrer un par un. Avant l'export, l'outil signale ceux qui restent à qualifier. L'utilisateur corrige aussi la nature ou le dossier d'un document, choisit l'exemplaire à garder, modifie les dossiers et leurs mots-clés.
6. Il exporte un ZIP rangé, avec les doublons écartés dans un dossier à part et un rapport CSV. Les fichiers d'origine ne sont ni déplacés ni supprimés.

## Utilisation

Télécharger le dépôt (bouton Code puis Download ZIP), le décompresser, puis ouvrir `index.html` dans Chrome, Edge ou Firefox. Garder le dossier `vendor` à côté de `index.html`.

## Limites connues

- Les PDF scannés et les photos de documents (JPG, PNG, WebP) sont lus par reconnaissance de texte en français, sur la machine, sur leurs trois premières pages. Comptez quelques secondes par page. L'option se désactive dans l'outil.
- Les anciens formats `.doc`, `.xls`, `.ppt` ne sont comparés qu'à l'identique : leur texte n'est pas lu.
- Le texte commun à une grande partie du lot (mentions légales d'un même fournisseur, gabarit commun) est ignoré pour juger un doublon, afin de ne pas confondre deux factures de mois différents.
- Pensé pour quelques centaines à quelques milliers de documents par lot.

## Bibliothèques embarquées

- [JSZip](https://stuk.github.io/jszip/) 3.10, licence MIT ou GPLv3 (`vendor/LICENSE-jszip.md`).
- [pdf.js](https://mozilla.github.io/pdf.js/) 3.11.174, licence Apache 2.0 (`vendor/LICENSE-pdfjs`).
- [docx-preview](https://github.com/VolodymyrBaydalka/docxjs), licence Apache 2.0 (`vendor/LICENSE-docx-preview`), pour l'aperçu des fichiers Word.
- [tesseract.js](https://github.com/naptha/tesseract.js) 5.1.1 et tesseract.js-core 5.1.1, licence Apache 2.0, avec le modèle français `4.0.0_best_int` de `@tesseract.js-data/fra` (`vendor/ocr/`). Le worker, le moteur WebAssembly et le modèle sont emballés dans des fichiers `.js` pour fonctionner en ouvrant `index.html` directement, sans serveur. Le worker contient une correction d'une ligne (nom de langue pour des données fournies en mémoire).
