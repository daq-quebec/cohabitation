# Cohabiter avec des êtres animaux en milieu urbain : que faire ?

Outil en ligne du **DAQ (Droit animalier Québec)**, pour les municipalités et les citoyens.
Il suit l'arbre de décision de la méthode, étape par étape (ÉTAPE 1 à 9, MESURES A, B, C et D, ÉCHEC).

**Site : https://daq-quebec.github.io/cohabitation/** (français) · **English: https://daq-quebec.github.io/cohabitation/?lang=en**

**Statut : version du 17 décembre 2026.** Les contenus évolueront au fil des réunions du DAQ.

## Responsable
Outil conçu et maintenu bénévolement par Charles Chaynes pour le DAQ. Pour toute modification, le contacter ou modifier `contenu.js` comme expliqué ci-dessous.

## Fichiers
- `index.html` : la page et son fonctionnement (ne pas modifier sans connaissances en HTML/JavaScript).
- `contenu.js` : **tous les textes en français** (situations, causes, mesures, délais, 22 fiches espèces, exemples). C'est le seul fichier à modifier pour changer un texte.
- `contenu.en.js` : **les mêmes textes en anglais**, même structure et même ordre. Quand un texte change dans `contenu.js`, le changer aussi ici.
- `logo-daq.png` : logo du DAQ.
- `docs/` : les deux documents d'une page proposés dans le bandeau, en français (`arbre-de-decision.pdf`, `schema-de-la-methode.pdf`) et en anglais (`decision-tree.pdf`, `method-diagram.pdf`), et leurs vignettes. Chaque carte du bandeau a deux boutons FR / EN ; l'image ouvre la version de la langue affichée. Pour les mettre à jour, déposer un nouveau PDF sous le même nom, puis refaire la vignette (image JPEG de la page, 340 × 440 px).
- `apercu.jpg` : image d'aperçu affichée quand on partage le lien (réseaux sociaux, messageries).
- Les exemples d’application (deux cas réels et un cas type, à titre indicatif) sont aussi dans `contenu.js` (bloc `DEMOS`) : textes par étape, choix, bilan prérempli, conclusion et sources.
- `photos/` : une photo par espèce (Wikimedia Commons ; auteur et licence indiqués dans `contenu.js` et sur chaque fiche).

## Deux langues, une seule adresse
- Le bouton « English » / « Français » en haut de page change la langue ; le choix est retenu pour la visite suivante.
- `?lang=en` à la fin de l'adresse ouvre directement la version anglaise (lien à partager aux médias anglophones) ; `?lang=fr` la version française. Sans rien, le site s'ouvre en français.
- Les textes de l'interface (boutons, titres) sont dans `index.html`, sous la forme `T("texte français","English text")`.
- En anglais : « animal being(s) » pour « être(s) animal(aux) », « wildlife » pour « de la faune ». Les sources gardent leur langue d'origine.

## Modifier un texte
1. Ouvrir `contenu.js` sur GitHub, cliquer sur le crayon (« Edit this file »).
2. Changer le texte **entre les guillemets**, sans retirer les guillemets ni les virgules.
3. Cliquer sur « Commit changes ». Le site se met à jour en une à deux minutes.
4. Si l'ancien texte s'affiche encore, changer la date `?v=…` dans `index.html` (ligne qui charge `contenu`) (cela force les navigateurs à recharger les textes).

Règles de rédaction : écrire « être animal » / « êtres animaux », jamais « animal » seul ; « étape par étape » ; couleurs : vert = mesures A et B, orange = mesure C, rouge = mesure D (échec), violet = problème connu, mais rien n'est fait.

## Mettre l'outil sur le site du DAQ
Le site est publié avec GitHub Pages. On peut mettre son lien sur daq.quebec (bouton ou lien), ou l'intégrer dans une page avec une balise `<iframe>`.

## Le bilan (étape 9)
- « Imprimer ou enregistrer en PDF » : une page de bilan avec le logo et la date (choisir « Enregistrer au format PDF » comme imprimante).
- « Envoyer le bilan au DAQ » : ouvre le logiciel de courriel de la personne, avec le bilan déjà rédigé, adressé à info@daq.quebec. Le PDF se joint à la main.
- Un envoi automatique (sans logiciel de courriel) demanderait un service externe de formulaire ; ce n'est pas en place.
