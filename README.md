# ClairVue — version 100% open source, sans API

Cette version ne dépend d'aucun service payant, d'aucune clé API, d'aucun
compte Claude/Anthropic ni Google. Tout tourne directement dans le
navigateur de la personne qui utilise le site.

## Ce qui a changé par rapport aux versions précédentes

- **Lecture du texte (OCR)** : par [Tesseract.js](https://github.com/naptha/tesseract.js),
  bibliothèque open source, gratuite, qui tourne entièrement dans le
  téléphone. Elle donne les positions exactes des blocs de texte sur la
  photo (pas des cadres estimés — de vraies coordonnées).
- **Traduction** : par des modèles [Helsinki-NLP/OPUS-MT](https://huggingface.co/Helsinki-NLP),
  open source, exécutés via [transformers.js](https://huggingface.co/docs/transformers.js),
  toujours dans le téléphone. Aucune donnée n'est envoyée où que ce soit.
- **Aucune fonction serveur** — ce n'est plus qu'un site statique (juste
  `index.html`). Le dossier `api/` et la clé `ANTHROPIC_API_KEY` d'avant
  ne sont plus nécessaires.

## Ce qu'il faut savoir avant d'utiliser cette version

**Qualité de traduction** : les modèles open source utilisés ici sont
sérieux mais moins précis qu'une IA comme Claude, surtout sur des phrases
complexes, du jargon, ou des paires de langues éloignées (ex :
japonais → français passe par l'anglais en interne, ce qui perd un peu
de nuance à chaque étape).

**Premier lancement plus lent** : la première fois qu'une langue est
utilisée, le navigateur télécharge son modèle de traduction (environ
50 à 100 Mo par paire de langues, depuis les serveurs publics de Hugging
Face — pas les miens ni ceux d'Anthropic). Ensuite, ce modèle reste en
mémoire dans le téléphone et les traductions suivantes sont rapides.

**Connexion internet nécessaire au premier usage** de chaque langue (pour
télécharger les bibliothèques et modèles depuis leurs CDN publics :
jsDelivr et Hugging Face). Une fois téléchargé, ça peut fonctionner hors
ligne.

**Langues disponibles** : volontairement limitées à 12 langues (français,
anglais, espagnol, allemand, italien, portugais, néerlandais, russe,
arabe, chinois, japonais, coréen) — celles où des modèles open source de
bonne qualité existent vraiment. Pas les 34 de la version précédente :
au-delà, la qualité des modèles disponibles devient trop mauvaise pour
être utile.

**Pas de schéma généré séparément** — à la place, les cadres colorés
affichés sur la photo *sont* le schéma : ce sont les zones de texte
réellement détectées par le programme, positionnées exactement là où
elles se trouvent sur l'image.

**Pas de sauvegarde/historique** — comme demandé, rien n'est enregistré.

## Déployer sur Vercel (ou n'importe quel hébergeur statique)

Comme il n'y a plus de backend, c'est plus simple qu'avant :

1. Crée un compte sur https://github.com et mets `index.html` dans un
   nouveau dépôt.
2. Va sur https://vercel.com, connecte-toi avec GitHub, "Add New" →
   "Project", sélectionne le dépôt.
3. Clique "Deploy" — pas de variable d'environnement à ajouter cette
   fois, pas de clé à créer.
4. Tu obtiens ton lien `xxxx.vercel.app`.

Ça fonctionne aussi tel quel sur GitHub Pages, Netlify, Cloudflare Pages,
ou n'importe quel hébergement de fichiers statiques — puisqu'il n'y a
plus aucune fonction serveur.

## Sur ton iPhone

1. Ouvre le lien dans Safari.
2. Choisis la langue du texte à lire et la langue cible.
3. Prends une photo — la première traduction dans une paire de langues
   prendra un peu plus de temps (téléchargement du modèle), les suivantes
   seront rapides.
4. Partager → Sur l'écran d'accueil, comme d'habitude.
