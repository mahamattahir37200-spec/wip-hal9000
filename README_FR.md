# wip-hal9000 — copie de Mahamat

## À quoi correspond ce code
Le chantier **HAL 9000** de Laurent : un assistant IA personnel local, vocal et « vivant », construit par générations successives qui cohabitent dans le même dépôt (194 fichiers, ~107 Python). Ce n'est pas un produit fini mais un atelier en cours (« wip »), avec plusieurs versions complètes côte à côte. À la racine, la V2 : `server.py` (FastAPI) orchestre un dialogue continu avec interruption intelligente, des presets de personnalités (Steiner, Asimov, Einstein, Nietzsche, Rimbaud, Kubrick…), une mémoire SQLite (interactions, profil, images générées), des plugins Python chargés depuis `plugins/`, et trois modules : `warmup.py` (dialogues pré-générés et TTS), `radio_manager.py` (radio IA en continu) et `installation.py` (séquence d'installation/onboarding parlée). Le dossier `ASIMOV/` est la version amplifiée : chat texte/voix (Whisper), documents et images, radio d'attente et en continu, mémoire en tiroirs, images en masse, recherche plein texte, « cerveau central » qui pré-génère des réponses probables, mode mains libres, auto-amélioration du code fichier par fichier avec validation, admin complète (prompts, clés, réglages). Autour gravitent des héritiers et variantes : `VOANH/` (noyau modulaire + 12 plugins activables : naissance, radio, galerie, actualités, coach, sources, codex, ISAC, graphiques, documents, archive, forge ; agent objectif → plan → exécution → synthèse ; création de plugins par l'IA), `melanchon/` (IA personnelle agentic auto-programmable, 7 chaînes de raisonnement, mémoire passé/présent/futur, arsenal GitHub), `speed/` (JARVIX, édition vitesse), `TOTAL/`, `voanh2027/`, `REPARATION1/` et `superman/` (atelier local assemblant Open WebUI, Text-Generation-WebUI, AutoGen et outils de scraping, alimenté par les clés Agnes). Chaque génération a son installateur Windows `.bat` tout-en-un.

On s'en sert ainsi (une seule génération à la fois, pas toutes) : 1) choisir la variante — `VOANH/` ou `melanchon/` pour le noyau modulaire le plus propre, `ASIMOV/` pour la version la plus riche ; 2) lancer son installateur `.bat` dans un dossier vide (il installe Python, dépendances type FastAPI/httpx/edge-tts/Whisper/ffmpeg et récupère les scripts) ; 3) coller ses clés Agnes dans le fichier/réglage prévu (`api_keys.txt` une par ligne pour ASIMOV) ; 4) le serveur démarre en local (http://127.0.0.1:8000) et le chat s'ouvre dans le navigateur ; 5) répondre au formulaire de « naissance », puis discuter en texte ou à la voix, activer les plugins, régler prompts et cooldown des clés dans l'admin.

Clés API : Agnes uniquement, en pool parallèle avec cooldown par clé (30 s par défaut dans ASIMOV, réglable) ; texte `agnes-3.0-flash` (repli `agnes-2.5-flash` à la racine), image `agnes-image-2.5-flash`. Pas de Mistral dans le code lu. **Présence d'un `keys.py` à la racine (et dans ASIMOV) : contenu non lu ici, à vérifier avant tout usage et à ne jamais republier avec de vraies clés.** Limites visibles : générations qui se recouvrent et se contredisent (il faut choisir, pas empiler), installateurs Windows qui téléchargent et installent beaucoup de choses (à lancer en connaissance de cause, dans un dossier dédié), fonctions d'auto-modification du code et de plugins générés par l'IA puissantes mais risquées sans relecture, ambition « conscience » très au-delà du vérifiable, et aucune garantie que chaque variante démarre du premier coup — c'est un chantier, pas une release.

Utilité pour Mahamat : **c'est la matière première la plus proche de son outil autonome** — noyau modulaire à plugins (VOANH/melanchon), mémoire SQLite en tiroirs, agent plan→exécution, pool de clés Agnes en parallèle avec cooldown, voix entrée/sortie, images en masse liées au contexte. À prendre comme une carrière de briques et d'idées à trier, pas comme un tout à adopter : choisir un noyau, le tester avec ses clés, garder ce qui marche pour produire packs commerces et contenu manettes, écarter le reste (radio, naissance Kubrick, conscience simulée : pas prioritaires pour vendre). Pas d'utilité directe Vitrine IA sans ce travail de tri.

## Fonctionnalités (d'après l'origine)
Voir description ci-dessus et README d'origine s'il existe. Ne pas supposer de fonction non présente dans les fichiers.

## Comment le lancer
Windows d'abord : chaque génération a son installateur `.bat` (par ex. `ASIMOV/install_asimov.bat`, `VOANH/VOANH.bat`, `melanchon/lfi.bat`, `superman/superman.bat`) à lancer dans un dossier vide/dédié ; il installe Python et les dépendances (FastAPI, uvicorn, httpx, edge-tts, Whisper, ffmpeg selon la variante), puis sert le chat sur http://127.0.0.1:8000 (Open WebUI de `superman/` sur le port 8080). Lire le README de la variante choisie avant de lancer quoi que ce soit ; ne pas mélanger les générations.

## Prérequis et clés
- Clés API Agnes de Mahamat, à coller uniquement dans le fichier/réglage prévu par la variante choisie (`api_keys.txt`, une par ligne, ou Admin > Clés), jamais en dur dans le code, jamais dans GitHub. Pas de Mistral dans le code lu.
- Connexion internet pour l'API Agnes et pour les installateurs (téléchargements Python/dépendances).
- Respecter les quotas fournisseurs : parallélisme oui (cooldown par clé prévu), contournement non.

## Origine exacte
- Auteur : Laurent Voanh
- Dépôt d'origine : LaurentVoanhcool/wip-hal9000
- Lien source : https://github.com/LaurentVoanhcool/wip-hal9000
- Copie prévue : https://github.com/mahamattahir37200-spec/wip-hal9000
- Date de copie préparée : 17 décembre 2026
- Licence écrite dans le dépôt d'origine : aucune détectée. Autorisation publique de copier et améliorer rapportée par Mahamat (vidéos TikTok de Laurent) ; trace à conserver. Usage personnel de Mahamat, pas de vente du code, pas de publication sous le nom de Laurent.

## Problèmes détectés et corrections
Aucune correction de code faite : copie telle quelle selon la règle de Mahamat. Points de vigilance relevés à la lecture du 24/12/2026 : un fichier `keys.py` existe à la racine (contenu volontairement non lu ici) — vérifier ce qu'il contient avant usage, le remplacer par ses propres clés via le mécanisme prévu et ne jamais le republier rempli ; installateurs `.bat` qui téléchargent et installent des logiciels (dossier dédié, relecture avant lancement) ; auto-modification du code et plugins générés par l'IA à valider avant activation ; plusieurs générations redondantes dans un même dépôt. Le scan du 17/12/2026 n'avait pas signalé de clé réelle, mais `keys.py` justifie une vérification manuelle par Mahamat.

## À quoi ça peut servir dans ton outil autonome
Carrière de briques pour l'outil autonome : noyau modulaire à plugins, mémoire en tiroirs, agent plan→exécution, pool de clés Agnes parallèle avec cooldown, voix et images en masse. À trier génération par génération, pas à adopter en bloc.
