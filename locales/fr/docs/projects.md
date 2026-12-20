# Fiches projets et preuves

La vérification de la documentation n'est pas un test d'exécution réel. Les sources sont figées au commit d'audit ; un rafraîchissement automatique des étoiles ne remet pas les fonctionnalités ni les licences au statut « vérifié ».


## [Biz Novel Studio](https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant)

Organise la production d'un roman entier autour de l'univers, des personnages, de l'écriture chapitre par chapitre et des contrôles.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Atelier desktop / auto-hébergé.
- Périmètre d'application : Anciennement AI Novel Writing Assistant ; la licence demande de vérifier en parallèle le noyau et les composants commerciaux.
- État de maintenance : Commits sur les 90 derniers jours ; 487 commits sur 30 jours, 1145 commits sur 90 jours.
- Licence : [AGPL-3.0 + conditions commerciales supplémentaires](https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant/blob/09e1ee021660f522bab34416c67bd500dab6fae1/LICENSE) ; Conditions de licence supplémentaires. La LICENSE liste l'AGPL et une autorisation commerciale distincte pour l'usage en service ; consigné dans les termes de l'auteur, sans réduire cela à un AGPL sans conditions.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant/blob/09e1ee021660f522bab34416c67bd500dab6fae1/README.md#L7).

## [Pagekin](https://github.com/EthanYoQ/Pagekin)

Atelier d'écriture long format, de la bible et du découpage de chapitres jusqu'au texte, à la relecture et à la révision.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Application de bureau.
- Périmètre d'application : Anciennement AI Novel Writer ; les modèles se branchent séparément ; distinguer le produit desktop principal du plugin DSH en version d'aperçu de développement.
- État de maintenance : Commits sur les 90 derniers jours ; 3414 commits sur 30 jours, 7816 commits sur 90 jours.
- Licence : [GPL-3.0](https://api.github.com/repos/EthanYoQ/Pagekin/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/EthanYoQ/Pagekin/blob/2bf8b5aac5fc3bc679a13843af221424941b93b5/README.md#L17).

## [StoryForge](https://github.com/yuanbw2025/storyforge)

Outil narratif local-first couvrant l'écriture de romans, l'adaptation de récits et les expériences interactives.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Atelier de création.
- Périmètre d'application : Inclut aussi scénarios, bandes dessinées et mondes interactifs ; il ne faut pas traiter toutes les fonctions comme des capacités d'écriture de prose.
- État de maintenance : Commits sur les 90 derniers jours ; 2915 commits sur 30 jours, 5283 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/yuanbw2025/storyforge/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/yuanbw2025/storyforge/blob/349051b8596a6795219dc37a7a1224b54ee94716/README.md#L15).

## [Reveric](https://github.com/looplj/reveric)

Atelier de création desktop reliant longs romans, adaptation de scénarios, storyboard, table de réalisation 3D et montage via des agents.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Atelier de création desktop local-first.
- Périmètre d'application : La branche par défaut est unstable ; le projet est BYOK — un stockage local des textes ne signifie pas que les données ne sortent pas lors de l'appel de modèles distants de texte, d'image, d'audio ou de vidéo.
- État de maintenance : Commits sur les 90 derniers jours ; 212 commits sur 30 jours, 440 commits sur 90 jours.
- Licence : [AGPL-3.0 + exigence d'attribution Section 7](https://github.com/looplj/reveric/blob/282f8e4c218abe566b2e70050d80b8eccf876a32/NOTICES) ; Conditions de licence supplémentaires. Les interfaces modifiées doivent conserver « Based on Reveric by looplj. » et le lien vers le projet d'origine ; une voie de licence commerciale est prévue et les matériaux tiers gardent leurs propres licences.
- Vérification fonctionnelle : 2026-11-06 ; [Source 1](https://github.com/looplj/reveric/blob/282f8e4c218abe566b2e70050d80b8eccf876a32/README.md#L76) · [Source 2](https://github.com/looplj/reveric/blob/282f8e4c218abe566b2e70050d80b8eccf876a32/README.md#L91).

## [novelWriter](https://github.com/saga-soft/novelWriter)

Éditeur local en texte brut pour romans longs combinant syntaxe proche du Markdown et balises légères pour assembler chapitres, notes et renvois.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Application bureau (texte brut style Markdown).
- Périmètre d'application : Entièrement local sans génération IA intégrée ; vise l'organisation structurée et le suivi de versions plutôt que la rédaction par LLM.
- État de maintenance : Commits sur les 90 derniers jours ; 51 commits sur 30 jours, 502 commits sur 90 jours.
- Licence : [GPL-3.0](https://github.com/saga-soft/novelWriter/blob/c9b05bec171a27ceae175360af88b52125cfb4df/LICENSE.md) ; Licence ouverte vérifiée. La LICENSE.md racine est GPL-3.0 selon GitHub SPDX ; les installateurs et dépendances tierces gardent leurs conditions.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/saga-soft/novelWriter/blob/c9b05bec171a27ceae175360af88b52125cfb4df/README.md#L9).

## [NeuroBook](https://github.com/notnotype/neuro-book)

Organise l'écriture long format avec éditeur, fichiers de projet et outils extensibles.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : IDE de création / version d'aperçu.
- Périmètre d'application : La v2 est en cours de refonte ; un studio d'écriture IA de ce type figure sur la roadmap et n'est pas déclaré livré au titre des fonctions des anciennes versions.
- État de maintenance : Commits sur les 90 derniers jours ; 5332 commits sur 30 jours, 12269 commits sur 90 jours.
- Licence : [AGPL-3.0](https://api.github.com/repos/notnotype/neuro-book/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/notnotype/neuro-book/blob/16cfeb9d589761ee823ab6e87bebeec58ba7abf1/README.md#L26).

## [Goink](https://github.com/sigpanic/goink)

Système d'écriture combinant décisions d'écriture par agent, mémoire structurée et vérifications d'état après rédaction.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Application de bureau.
- Périmètre d'application : Nécessite la configuration d'un modèle ; la « prise de décision en temps réel » est une description de conception du projet, pas une qualité mesurée.
- État de maintenance : Commits sur les 90 derniers jours ; 16 commits sur 30 jours, 363 commits sur 90 jours.
- Licence : [AGPL-3.0](https://api.github.com/repos/sigpanic/goink/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/sigpanic/goink/blob/c6a221c3b9a2b1c14db3ecc5028844b9c4e4449e/README.md#L6).

## [Denova](https://github.com/alfredxw/denova)

Réunit romans, histoires interactives, bases documentaires et outils d'agents dans un même espace de travail.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Plateforme de création.
- Périmètre d'application : Couvre aussi le jeu de rôle ; les fonctions d'expérience de jeu ne valent pas une capacité de génération automatique de romans longs.
- État de maintenance : Commits sur les 90 derniers jours ; 44 commits sur 30 jours, 256 commits sur 90 jours.
- Licence : [Apache-2.0](https://api.github.com/repos/alfredxw/denova/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/alfredxw/denova/blob/94562b4e918da50487f609fa27522f339eba9bec/README.md#L58).

## [OpenFic](https://github.com/syrizelink/OpenFic)

Co-création long format appuyée sur la bible, les personnages et des workflows Prompt / Agent personnalisables.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Application multiplateforme.
- Périmètre d'application : La position officielle écarte explicitement le scénario d'un roman entier obtenu automatiquement à partir d'un seul prompt.
- État de maintenance : Commits sur les 90 derniers jours ; 27 commits sur 30 jours, 97 commits sur 90 jours.
- Licence : [Apache-2.0](https://api.github.com/repos/syrizelink/OpenFic/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/syrizelink/OpenFic/blob/efcfd94ce12f795fac597f9265fd817aa4afeb29/README.md#L15).

## [easy-writing](https://github.com/yilujian/easy-writing)

Édition locale des chapitres, statistiques de frappe, assistance à la création par IA et gestion des œuvres.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Application de bureau.
- Périmètre d'application : L'écriture de base fonctionne hors ligne ; les appels à l'IA et les fonctions en ligne relèvent de conditions d'exécution distinctes.
- État de maintenance : Commits sur les 90 derniers jours ; 3 commits sur 30 jours, 15 commits sur 90 jours.
- Licence : [AGPL-3.0](https://api.github.com/repos/yilujian/easy-writing/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/yilujian/easy-writing/blob/75b5b1f3704fa9ff8df42557b9bf7ec348b9135c/README.md#L3).

## [Novel Studio](https://github.com/bbaz123/novel-studio)

Éditeur couplant bible narrative, état des personnages, gestion des fils rouges et contrôles de cohérence.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Atelier web local.
- Périmètre d'application : La branche par défaut est Experimental-Version-v1.0 ; une branche expérimentale ne s'assimile pas à une version stable.
- État de maintenance : Commits sur les 90 derniers jours ; 8 commits sur 30 jours, 130 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/bbaz123/novel-studio/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/bbaz123/novel-studio/blob/fda67b0a19b9819c8e61ea62a06a4f9ea456ada2/README.md#L5).

## [AI Novel Generator](https://github.com/YILING0013/AI_NovelGenerator)

Garde personnages, relations, plan narratif et texte dans un projet ; après génération des candidats, l'auteur relit et sauvegarde.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Atelier local.
- Périmètre d'application : Consigné selon le README actuel ; ne reprend pas la promotion d'une génération de roman entier en un clic héritée des anciennes versions.
- État de maintenance : Commits sur les 90 derniers jours ; 0 commits sur 30 jours, 5 commits sur 90 jours.
- Licence : [AGPL-3.0](https://api.github.com/repos/YILING0013/AI_NovelGenerator/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/YILING0013/AI_NovelGenerator/blob/a61674fad4dd6c4c5fa9a2ad2f12b667109e628a/README.md#L13).

## [Vela](https://github.com/heider-x/vela)

Combine plan, premier jet, réécriture et relecture avec une base documentaire RAG locale.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : IDE de bureau.
- Périmètre d'application : Un stockage local ne signifie pas que le manuscrit ne sortira pas lors de l'appel d'un modèle distant.
- État de maintenance : Commits sur les 90 derniers jours ; 0 commits sur 30 jours, 10 commits sur 90 jours.
- Licence : [GPL-3.0](https://api.github.com/repos/heider-x/vela/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/heider-x/vela/blob/4ab34640d33d9bb560c313fac8788a83aba18884/README.md#L22).

## [NovelClaw](https://github.com/iLearn-Lab/NovelClaw)

Organise la création au long cours autour de brouillons de chapitres, d'exécutions inspectables, de relecture et d'une mémoire éditable.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Atelier auto-hébergé.
- Périmètre d'application : Le multi-agent est un mécanisme de workflow, pas un avantage vérifié sur la qualité d'un roman entier.
- État de maintenance : Commits sur les 90 derniers jours ; 0 commits sur 30 jours, 3 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/iLearn-Lab/NovelClaw/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/iLearn-Lab/NovelClaw/blob/eac2fda3534205f5c70732e653b6f07a575f5ac9/README.md#L13).

## [51mazi](https://github.com/xiaoshengxianjun/51mazi)

Éditeur de romans et assistant de création, avec écriture par IA et ressources créatives.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Application de bureau.
- Périmètre d'application : L'édition classique, le texte par IA et les capacités d'image dépendent de configurations différentes.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/xiaoshengxianjun/51mazi/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/xiaoshengxianjun/51mazi/blob/5a5f9d002cad1435e130de8bd1826d3cf46da592/README.md#L1).

## [ai-novelist](https://github.com/FlickeringLamp/ai-novelist)

Exploration de la co-création de texte avec l'IA par appels d'outils et boucle de rétroaction humaine.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Outil de création de bureau.
- Périmètre d'application : Le projet déclare certaines capacités d'agent à un stade précoce et ne fournit pas de génération de roman en un clic prête à l'emploi.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/FlickeringLamp/ai-novelist/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/FlickeringLamp/ai-novelist/blob/fe09caf699c961e1ce7ca7c4e4dd78313a4de7c9/README.md#L6).

## [xnovelist](https://github.com/giapnguyen74/xnovelist)

Organise les manuscrits localement dans le navigateur, avec assistance d'écriture par IA sur le modèle de votre choix.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Application locale dans le navigateur.
- Périmètre d'application : Stockage et sauvegardes du navigateur sont à votre charge ; les données ne suivent pas le même chemin selon un modèle distant ou local.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/giapnguyen74/xnovelist/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/giapnguyen74/xnovelist/blob/7abd8c1252fdf65120feeef3c977fc3283c08bfc/README.md#L21).

## [Agnes Creative OS](https://github.com/MXD706/agnes)

Atelier de roman couvrant univers, personnages, intrigue, chapitres, relecture et mémoire longue.

- Catégorie : Logiciels et ateliers d'écriture de romans ; forme : Atelier local.
- Périmètre d'application : Le dépôt déclare explicitement ne pas avoir de licence ; conservé comme indice de code source visible.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [À vérifier](https://api.github.com/repos/MXD706/agnes/license) ; Licence à vérifier. Aucune identification explicite de licence ouverte ; le manque de vérification est consigné.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/MXD706/agnes/blob/f328b918f2b75e40bb3d04d0ed3ec80ba989a0c1/README.md#L7).

## [InkOS](https://github.com/Narcooo/inkos)

Système d'agents de création pour la planification narrative, l'écriture, la relecture et la révision.

- Catégorie : Agents d'écriture automatisés et moteurs de création ; forme : Agent de création / atelier.
- Périmètre d'application : Romans, scénarios, contenu interactif et traduction sont dans le périmètre ; le modèle choisi et la relecture humaine influencent toujours les résultats.
- État de maintenance : Commits sur les 90 derniers jours ; 6 commits sur 30 jours, 103 commits sur 90 jours.
- Licence : [AGPL-3.0](https://api.github.com/repos/Narcooo/inkos/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/Narcooo/inkos/blob/53adac4e974b54dafda975edc4edd07cad364c18/README.md#L6).

## [Openwrite](https://github.com/LiPu-jpg/Openwrite)

Organisation de la création de romans, du traitement du style et de la modération de contenu par workflows IA.

- Catégorie : Agents d'écriture automatisés et moteurs de création ; forme : Moteur de création.
- Périmètre d'application : C'est un moteur d'écriture ; le mode d'exécution concret et les modèles requis suivent la configuration actuelle du dépôt.
- État de maintenance : Commits sur les 90 derniers jours ; 10 commits sur 30 jours, 164 commits sur 90 jours.
- Licence : [Apache-2.0](https://api.github.com/repos/LiPu-jpg/Openwrite/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/LiPu-jpg/Openwrite/blob/a8b9e782a9d27c50edbea1e9beb36b8d45d47f5b/README.md#L10).

## [Fibb](https://github.com/Ckokoski/Fibb)

Agent d'écriture autonome local-first pour auteurs de fiction et non-fiction reliant recherche, plan, rédaction, révision, mise en page et lancement via clés personnelles.

- Catégorie : Agents d'écriture automatisés et moteurs de création ; forme : Agent d'écriture autonome local-first.
- Périmètre d'application : Le README signale un statut BETA en refonte active par phases ; interfaces et stabilité du pipeline restent mouvantes.
- État de maintenance : Commits sur les 90 derniers jours ; 0 commits sur 30 jours, 73 commits sur 90 jours.
- Licence : [MIT](https://github.com/Ckokoski/Fibb/blob/02effe46dd3b6115b2645d64bb62025719633da1/LICENSE) ; Licence ouverte vérifiée. La LICENSE racine est MIT selon GitHub SPDX ; les appels aux modèles suivent les conditions des fournisseurs choisis.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/Ckokoski/Fibb/blob/02effe46dd3b6115b2645d64bb62025719633da1/README.md#L3) · [Source 2](https://github.com/Ckokoski/Fibb/blob/02effe46dd3b6115b2645d64bb62025719633da1/README.md#L14).

## [novel-harness / Storyteller](https://github.com/Dankular/Storyteller)

Écriture long format par chapitres, appuyée sur la bible narrative, les points d'intrigue, le registre des fils rouges et la cohérence.

- Catégorie : Agents d'écriture automatisés et moteurs de création ; forme : Harness d'écriture.
- Périmètre d'application : Le nom dans le README actuel est novel-harness, le dépôt reste Storyteller ; une seule entrée conservée.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [À vérifier](https://api.github.com/repos/Dankular/Storyteller/license) ; Licence à vérifier. Aucune identification explicite de licence ouverte ; le manque de vérification est consigné.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/Dankular/Storyteller/blob/cc7d3da8af30c9f3417987848e0ce36cf88cfea1/README.md#L3).

## [Novelist Agent](https://github.com/AxolDad/novelist)

Maintient personnages, intrigue et ton d'un long roman via une mémoire en base de données et des relectures par plusieurs voies.

- Catégorie : Agents d'écriture automatisés et moteurs de création ; forme : Système d'agents / Alpha.
- Périmètre d'application : Marqué Alpha par l'auteur ; le vote d'agents relecteurs ne vaut pas validation de la qualité littéraire par un humain.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [À vérifier](https://api.github.com/repos/AxolDad/novelist/license) ; Licence à vérifier. Aucune identification explicite de licence ouverte ; le manque de vérification est consigné.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/AxolDad/novelist/blob/e8a73582117e111a7fec1d233fcba846175619f8/README.md#L10).

## [Long-Novel-GPT](https://github.com/MaoXiaoYuZ/Long-Novel-GPT)

Génération de romans longs par expansion hiérarchique : plan, chapitres puis texte.

- Catégorie : Agents d'écriture automatisés et moteurs de création ; forme : Générateur long format / Agent.
- Périmètre d'application : Le roman complet en un clic et une partie des capacités de planification annoncés dans le README restent inscrits à des plans ultérieurs ; l'approche hiérarchique précoce est conservée, sans revendiquer de livre auto-produit validé.
- État de maintenance : Aucun commit depuis plus de 365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [À vérifier](https://api.github.com/repos/MaoXiaoYuZ/Long-Novel-GPT/license) ; Licence à vérifier. GitHub n'indique aucun fichier de licence, la licence reste donc à vérifier ; aucun droit sur les modèles ou les œuvres d'exemple n'est présumé.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/MaoXiaoYuZ/Long-Novel-GPT/blob/107c31e54686947a6d00404e332475a60b66e630/readme.md#L19).

## [Kimi Writing Agent](https://github.com/Doriandarko/kimi-writer)

S'appuie sur le modèle pour planifier, écrire, gérer les fichiers et reprendre la création long format à partir de résumés du contexte.

- Catégorie : Agents d'écriture automatisés et moteurs de création ; forme : CLI / Agent.
- Périmètre d'application : Conçu par défaut autour de kimi-k2-thinking ; les démonstrations de l'auteur ne valent pas un benchmark multi-modèles.
- État de maintenance : Aucun commit depuis plus de 365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [MIT + clause d'attribution commerciale](https://github.com/Doriandarko/kimi-writer/blob/1a97fd5696ad78d373c6defe53279f69ae1b7dfb/LICENSE) ; Conditions de licence supplémentaires. La LICENSE contient une exigence explicite d'attribution pour l'usage commercial ; GitHub ne l'identifie pas comme un SPDX standard.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/Doriandarko/kimi-writer/blob/1a97fd5696ad78d373c6defe53279f69ae1b7dfb/README.md#L3).

## [Oh Story](https://github.com/zenstory-ai/oh-story-claudecode)

Workflows de Skills couvrant l'étude du roman web, l'analyse de textes, l'écriture courte et longue et la révision.

- Catégorie : Skills et cadres méthodologiques pour le long format ; forme : Pack de Skills pour agent.
- Périmètre d'application : S'exécute dans un agent existant ; ne pas confondre collecte de documentation et efficacité de génération de texte.
- État de maintenance : Commits sur les 90 derniers jours ; 39 commits sur 30 jours, 143 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/zenstory-ai/oh-story-claudecode/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/zenstory-ai/oh-story-claudecode/blob/0b5cf2a7a37d605706f6406b66526f6d6d714141/README.md#L8).

## [chinese-novelist](https://github.com/PenglongHuang/chinese-novelist-skill)

Assiste l'écriture de romans en chinois par questions-réponses, mémoire de création et contraintes par chapitre.

- Catégorie : Skills et cadres méthodologiques pour le long format ; forme : Agent Skill.
- Périmètre d'application : Dépend d'un agent et d'un modèle externes ; un nombre de chapitres promis n'est pas un taux d'achèvement mesuré.
- État de maintenance : Commits sur les 90 derniers jours ; 18 commits sur 30 jours, 56 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/PenglongHuang/chinese-novelist-skill/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/PenglongHuang/chinese-novelist-skill/blob/507d41567925eab520ad459db08fda83813e8051/README.md#L5).

## [webnovel-writer-opencode](https://github.com/lujih/webnovel-writer-opencode)

Adapte le workflow de série web long format à OpenCode et ajoute des capacités de pilotage d'écriture.

- Catégorie : Skills et cadres méthodologiques pour le long format ; forme : Portage / extension OpenCode.
- Périmètre d'application : Dérivation explicite de webnovel-writer ; la différence d'hôte est consignée à part et le projet n'est pas traité comme sans lien.
- État de maintenance : Commits sur les 90 derniers jours ; 91 commits sur 30 jours, 262 commits sur 90 jours.
- Licence : [GPL-3.0](https://api.github.com/repos/lujih/webnovel-writer-opencode/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/lujih/webnovel-writer-opencode/blob/d6b3b143500c3118bcec42e051825ed0c10dddc8/README.md#L1).

## [webnovel-writer](https://github.com/lingfengQAQ/webnovel-writer)

Série web long format appuyée sur une planification hiérarchique, l'état de l'histoire et la récupération contextuelle.

- Catégorie : Skills et cadres méthodologiques pour le long format ; forme : Plugin / Skill pour agent.
- Périmètre d'application : Branches et versions de l'hôte diffèrent ; la catégorie suit la branche par défaut vérifiée, pas la promotion d'une branche de développement.
- État de maintenance : Commits sur les 90 derniers jours ; 11 commits sur 30 jours, 26 commits sur 90 jours.
- Licence : [GPL-3.0](https://api.github.com/repos/lingfengQAQ/webnovel-writer/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/lingfengQAQ/webnovel-writer/blob/b38056ec3ae288af613c0af162d648e4a4e8825c/README.md#L15).

## [Oh Story DSH](https://github.com/zenstory-ai/oh-story-dsh)

Extension narrative pour DeepSeek Harness réunissant quatre espaces visuels : feuilleton web, micro-drame, jeu narratif et récapitulatif vidéo.

- Catégorie : Skills et cadres méthodologiques pour le long format ; forme : Extension visuelle (DeepSeek Harness).
- Périmètre d'application : Dépend de l'hôte DeepSeek Harness et de clés de modèles externes ; ne constitue pas un générateur autonome hors ligne.
- État de maintenance : Commits sur les 90 derniers jours ; 13 commits sur 30 jours, 50 commits sur 90 jours.
- Licence : [MIT](https://github.com/zenstory-ai/oh-story-dsh/blob/149467b5e469a7ffb4bdea7c45d27d189fef9e35/LICENSE) ; Licence ouverte vérifiée. La LICENSE racine est MIT selon GitHub SPDX ; les APIs de modèles et actifs externes ont leurs propres licences.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/zenstory-ai/oh-story-dsh/blob/149467b5e469a7ffb4bdea7c45d27d189fef9e35/README.md#L8).

## [QianBi-Novel](https://github.com/GLFzr/QianBi-Novel)

Atelier local BYOK de co-écriture de romans web combinant bible indexée, garde-fous déterministes par regex et relecture en trois couches.

- Catégorie : Skills et cadres méthodologiques pour le long format ; forme : Atelier de co-écriture à garde-fous (Bureau).
- Périmètre d'application : Le README précise une bêta publique uniquement en chinois simplifié sous Windows avec clés utilisateur et sans interface anglaise prévue.
- État de maintenance : Commits sur les 90 derniers jours ; 3 commits sur 30 jours, 160 commits sur 90 jours.
- Licence : [MIT](https://github.com/GLFzr/QianBi-Novel/blob/ff9b4f0363e91fbb2121c93c22c1b845a4300ba3/LICENSE) ; Licence ouverte vérifiée. La LICENSE racine est MIT selon GitHub SPDX ; modèles branchés et textes importés conservent leurs propres licences.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/GLFzr/QianBi-Novel/blob/ff9b4f0363e91fbb2121c93c22c1b845a4300ba3/README.md#L12) · [Source 2](https://github.com/GLFzr/QianBi-Novel/blob/ff9b4f0363e91fbb2121c93c22c1b845a4300ba3/README.md#L15).

## [FuFu](https://github.com/usagifufu/FuFu-Novel-Writing)

Flux d'écriture long format organisant recherche, bible, plan, fils rouges, chapitres et relecture.

- Catégorie : Skills et cadres méthodologiques pour le long format ; forme : Pack de Skills WorkBuddy.
- Périmètre d'application : Dépend d'un agent hôte ; citer ou fusionner les méthodes d'autres projets n'implique pas que leur efficacité réelle ait été mesurée par ce catalogue.
- État de maintenance : Commits sur les 90 derniers jours ; 0 commits sur 30 jours, 8 commits sur 90 jours.
- Licence : [À vérifier](https://api.github.com/repos/usagifufu/FuFu-Novel-Writing/license) ; Licence à vérifier. Aucune identification explicite de licence ouverte ; le manque de vérification est consigné.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/usagifufu/FuFu-Novel-Writing/blob/7441bfd6c27e2d79be8a3b09d566910e58cbcfc8/README.md#L1).

## [novel-writing-framework](https://github.com/LAY-lgtm/novel-writing-framework)

Plan, rédaction chapitre par chapitre, auto-contrôle et adaptation aux plateformes, formalisés en méthode d'écriture industrialisée.

- Catégorie : Skills et cadres méthodologiques pour le long format ; forme : Méthodologie / Skill pour agent.
- Périmètre d'application : Essentiellement de la documentation et des règles ; ni logiciel desktop autonome, ni système garantissant des revenus.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/LAY-lgtm/novel-writing-framework/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/LAY-lgtm/novel-writing-framework/blob/76291596ae91047743fc620b9647971f034acf7a/README.md#L5).

## [long-novel-writer](https://github.com/jiaw-Zh/long-novel-writer)

Gère une série au long cours autour de résumés hiérarchiques et d'un registre des faits du récit.

- Catégorie : Skills et cadres méthodologiques pour le long format ; forme : Skill d'écriture long format.
- Périmètre d'application : Le volume de mots visé n'est qu'un objectif de conception, pas un test de charge uniforme réalisé.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [À vérifier](https://api.github.com/repos/jiaw-Zh/long-novel-writer/license) ; Licence à vérifier. Aucune identification explicite de licence ouverte ; le manque de vérification est consigné.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/jiaw-Zh/long-novel-writer/blob/ec1604e414bfafece8142f469b05a960d21b3a9a/README.md#L1).

## [Novel Writer Skill](https://github.com/xin-yi33/-novel-writer-skill)

Skill de création de roman web couvrant séquenciers, mémoire long format et aide au blocage, incluant un guide qualité de fiction chinoise en 8 dimensions.

- Catégorie : Skills et cadres méthodologiques pour le long format ; forme : Paquet Skill.
- Périmètre d'application : L'application des critères dépend du respect des consignes par l'agent hôte ; la publication automatisée reste optionnelle via MCP.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/xin-yi33/-novel-writer-skill/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/xin-yi33/-novel-writer-skill/blob/d01ba0d157740de1557dbbb084877cc0ab7f3341/README.md#L5).

## [xin-skills Verrou de Style](https://github.com/oscar-wang-xin/xin-skills)

Extrait des spécifications stylistiques en dix dimensions et des statistiques de prose en Skills prêts à l'emploi, incluant 139 profils de style.

- Catégorie : Extraction de style et modélisation de voix ; forme : Ensemble de Skills.
- Périmètre d'application : Cible uniquement le point de vue, le rythme des phrases et les dialogues sans copier les intrigues ; dépend d'un agent hôte.
- État de maintenance : Commits sur les 90 derniers jours ; 27 commits sur 30 jours, 28 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/oscar-wang-xin/xin-skills/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les profils modélisent des traits statistiques sans céder les droits des œuvres sources.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/oscar-wang-xin/xin-skills/blob/a24b7a742c21ff72761901031ff0275c511372b3/README.md#L3).

## [Writing Voice Skill](https://github.com/shannhk/writing-voice-skill)

Extrait l'ADN d'une voix d'écriture via une analyse cognitive en 6 couches (motifs de surface, architecture psychologique, rythmes, syntaxe) vers JSON et rapport.

- Catégorie : Extraction de style et modélisation de voix ; forme : Skill.
- Périmètre d'application : Analyse de voix généraliste (périmètre adjacent) ; le README mentionne MIT mais aucun fichier LICENSE ne figure à la racine.
- État de maintenance : Commits sur les 90 derniers jours ; 1 commits sur 30 jours, 1 commits sur 90 jours.
- Licence : [À vérifier](https://api.github.com/repos/shannhk/writing-voice-skill/license) ; Licence à vérifier. L'API GitHub ne détecte aucune licence et le fichier LICENSE racine manque ; le README indique MIT.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/shannhk/writing-voice-skill/blob/7addf84e7fcacb12a0a23f783cb53a3df158f546/README.md#L3).

## [WriterDNA](https://github.com/liangjfblue/writer-dna)

Distillateur de style à double voie (voix personnelle et technique) construisant un wiki stylistique traçable et compilant un Skill avec correction en direct.

- Catégorie : Extraction de style et modélisation de voix ; forme : Outil de distillation de Skill.
- Périmètre d'application : Outil généraliste couvrant articles et fiction (périmètre adjacent) ; aucun fichier LICENSE présent à la racine.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [À vérifier](https://api.github.com/repos/liangjfblue/writer-dna/license) ; Licence à vérifier. Aucune licence ouverte détectée par l'API GitHub ni à la racine du dépôt ; réserve conservée.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/liangjfblue/writer-dna/blob/746d3117dfdde675623ea0442e89f18450e6e1d6/README.md#L5).

## [Style Alchemy](https://github.com/snowmays/style-alchemy)

Normalise des corpus de textes et en extrait cinq dimensions universelles vers un rapport, un fichier style_profile.yaml et un Skill write-as dédié.

- Catégorie : Extraction de style et modélisation de voix ; forme : Paquet Skill.
- Périmètre d'application : Conçu pour essais et billets de blog (périmètre adjacent) ; rappelle les limites juridiques liées à l'imitation de personnes vivantes.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/snowmays/style-alchemy/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/snowmays/style-alchemy/blob/b17cfa6e23433ac0e44ca6d899ac9922aaa0b240/README.md#L7).

## [ai-novel-workspace](https://github.com/cminn10/ai-novel-workspace)

Espace de travail agnostique qui extrait des guides stylistiques sur 9 axes généraux et 7 axes propres au chinois, avec hiérarchie de règles à 4 niveaux et vérification de cohérence.

- Catégorie : Extraction de style et modélisation de voix ; forme : Espace de travail et Skill.
- Périmètre d'application : Repose sur des règles Markdown structurées et des sous-agents de l'hôte plutôt que sur un logiciel binaire autonome.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/cminn10/ai-novel-workspace/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/cminn10/ai-novel-workspace/blob/f42921fcefc221ee4e46ef4c014f556e277d259a/README.md#L5).

## [style-extract-skill](https://github.com/atifmanzoorali/style-extract-skill)

Extracteur de voix sans corpus préalable reposant sur un entretien éditorial en 5 blocs et 15 questions pour produire règles de ton et liste d'interdits explicite.

- Catégorie : Extraction de style et modélisation de voix ; forme : Skill.
- Périmètre d'application : Skill généraliste en anglais orienté entretien sans échantillons (périmètre adjacent, 0 étoile) ; aucun fichier LICENSE.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [À vérifier](https://api.github.com/repos/atifmanzoorali/style-extract-skill/license) ; Licence à vérifier. Aucune licence ouverte identifiée via l'API GitHub ou la racine du dépôt ; réserve conservée.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/atifmanzoorali/style-extract-skill/blob/ba74e9960ecb477495dcca42bb712673a24c0df8/README.md#L3).

## [DeepSeek Harness Prose Standard](https://github.com/deepseek-ai/deepseek-harness)

Skill officiel `dsh-prose-standard` de DeepSeek dans le dépôt deepseek-harness : une norme éditoriale et un flux de revue pour la documentation du dépôt, JSDoc/commentaires de code, notes de test, README, Agent Notes, prompts et textes d'interface qui préserve chaque proposition contractuelle en supprimant transcriptions de raisonnement, répétitions et décoration.

- Catégorie : Révision stylistique, détemplatisation et contrôle qualité ; forme : Skill d'agent de norme de prose à l'échelle du dépôt.
- Périmètre d'application : Son périmètre réel est l'écriture technique et les commentaires de code dans le dépôt deepseek-harness, pas l'édition générale de prose chinoise pour retirer le style IA ni la révision de fiction ; SKILL.md exige un scope explicite, exclut vendor/ et les Agent Notes archivées par défaut, et dépend de l'AGENTS.md, des chemins de documentation et des scripts de vérification du dépôt : il ne s'applique pas directement à la prose de roman. La suggestion du post de confier la norme à un agent pour en distiller un Skill personnel anti-style-IA est une adaptation secondaire, pas une fonction officielle du dépôt, et son effet n'est pas vérifié. Le Skill se présente comme guidance, not a script/checklist, et ne fournit aucun détecteur automatique ; il requiert un agent hôte. MIT couvre le code du dépôt ; exemples et contenus tiers gardent leurs conditions.
- État de maintenance : Commits sur les 90 derniers jours ; 2611 commits sur 30 jours, 12573 commits sur 90 jours.
- Licence : [MIT](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/LICENSE) ; Licence ouverte vérifiée. La LICENSE racine du dépôt est MIT (Copyright 2026 DeepSeek), conforme au SPDX GitHub ; exemples et contenus tiers gardent leurs conditions.
- Vérification fonctionnelle : 2026-12-17 ; [Source 1](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/.agents/skills/dsh-prose-standard/SKILL.md#L3) · [Source 2](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/.agents/skills/dsh-prose-standard/SKILL.md#L8) · [Source 3](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/.agents/skills/dsh-prose-standard/SKILL.md#L16) · [Source 4](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/.agents/skills/dsh-prose-standard/SKILL.md#L22) · [Source 5](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/.agents/skills/dsh-prose-standard/SKILL.md#L38) · [Source 6](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/.agents/skills/dsh-prose-standard/SKILL.md#L58) · [Source 7](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/.agents/skills/dsh-prose-standard/SKILL.md#L63) · [Source 8](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/.agents/skills/dsh-prose-standard/SKILL.md#L77) · [Source 9](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/.agents/skills/dsh-prose-standard/references/examples.md#L3) · [Source 10](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/.agents/skills/dsh-prose-standard/references/examples.md#L13) · [Source 11](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/LICENSE#L1).

## [Humanizer](https://github.com/blader/humanizer)

Contrôle et réécrit le texte à partir des traits d'écriture IA courants.

- Catégorie : Révision stylistique, détemplatisation et contrôle qualité ; forme : Skill de lissage en anglais.
- Périmètre d'application : Révision stylistique anglaise générale ; la qualité romanesque n'est pas évaluée séparément.
- État de maintenance : Commits sur les 90 derniers jours ; 33 commits sur 30 jours, 86 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/blader/humanizer/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/blader/humanizer/blob/0ef9fe5bc3572734fd3ae6c448fe00a30cd5dcf0/README.md#L8).

## [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing)

Diagnostique et réécrit le style IA template, avec des modes détection seule et édition en place.

- Catégorie : Révision stylistique, détemplatisation et contrôle qualité ; forme : Agent Skill / outil de vérification.
- Périmètre d'application : Révision d'écriture générale ; réduire les formulations type ne prouve pas l'identité de l'auteur du texte.
- État de maintenance : Commits sur les 90 derniers jours ; 130 commits sur 30 jours, 346 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/conorbronsdon/avoid-ai-writing/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/conorbronsdon/avoid-ai-writing/blob/ccc8fc486c3a1dd6cc00be6258a6db3b12e801d3/README.md#L5).

## [Humanize KR (im-not-ai)](https://github.com/epoko77-ai/im-not-ai)

Skill CLI pour le coréen qui repère et reformule tournures traduites et parallélismes mécaniques sur 10 catégories et 85 sous-motifs sans toucher aux faits ni chiffres.

- Catégorie : Révision stylistique, détemplatisation et contrôle qualité ; forme : Skill CLI d'humanisation en coréen.
- Périmètre d'application : Dédiée au polissage de textes coréens (référence multilingue adjacente), non adaptée à la sérialisation de romans chinois ou anglais.
- État de maintenance : Commits sur les 90 derniers jours ; 87 commits sur 30 jours, 194 commits sur 90 jours.
- Licence : [MIT](https://github.com/epoko77-ai/im-not-ai/blob/e9793d75a584169108906ee5f7332b27898efef4/LICENSE) ; Licence ouverte vérifiée. La LICENSE racine est MIT selon GitHub SPDX ; les taux de réduction proviennent des notes d'évaluation de l'auteur.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/epoko77-ai/im-not-ai/blob/e9793d75a584169108906ee5f7332b27898efef4/README.md#L9) · [Source 2](https://github.com/epoko77-ai/im-not-ai/blob/e9793d75a584169108906ee5f7332b27898efef4/README.md#L11).

## [Sepia](https://github.com/Nanako0129/sepia)

Répare d'abord la structure narrative du roman, puis les phrases ; les règles s'appliquent selon le genre et le contexte.

- Catégorie : Révision stylistique, détemplatisation et contrôle qualité ; forme : Agent Skill.
- Périmètre d'application : Sépare la révision romanesque du mode articles professionnelles ; « dé-IA » n'est pas présenté comme une garantie de contournement des détecteurs.
- État de maintenance : Commits sur les 90 derniers jours ; 23 commits sur 30 jours, 119 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/Nanako0129/sepia/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/Nanako0129/sepia/blob/0eb11d6c64c962fcc35f596c167c6e38045d6cb8/README.md#L7) · [Source 2](https://github.com/Nanako0129/sepia/blob/0eb11d6c64c962fcc35f596c167c6e38045d6cb8/README.zh-CN.md#L7).

## [SimpleEnglish](https://github.com/AminBlg/SimpleEnglish)

Skill d'agent qui fait écrire aux LLM leur documentation et leurs réponses en anglais contrôlé ASD-STE100 : phrases courtes, voix active, un sens par mot ; simple par défaut, strict sur demande.

- Catégorie : Révision stylistique, détemplatisation et contrôle qualité ; forme : Skill d'écriture en anglais contrôlé.
- Périmètre d'application : Porte sur la lisibilité des textes techniques en anglais, pas sur le récit de fiction, les manuscrits chinois ni la créativité stylistique ; le chiffre de -95 % de défauts du README vient des evals de l'auteur, recalculés à chaque push en CI par evals/check_numbers.py à partir des fichiers bruts versionnés, et ne constituent pas un benchmark tiers ; l'installation via le CLI skills n'apporte que la skill, sans le hook de session ni le style de sortie.
- État de maintenance : Commits sur les 90 derniers jours ; 37 commits sur 30 jours, 46 commits sur 90 jours.
- Licence : [MIT](https://github.com/AminBlg/SimpleEnglish/blob/300432a9e4c473229a7049ab61b8ca2522d9214c/LICENSE) ; Licence ouverte vérifiée. La LICENSE racine est MIT ; les données d'évaluation, le texte de la spécification ASD-STE100 et les matériaux tiers suivent leurs sources propres.
- Vérification fonctionnelle : 2026-11-26 ; [Source 1](https://github.com/AminBlg/SimpleEnglish/blob/300432a9e4c473229a7049ab61b8ca2522d9214c/README.md#L6) · [Source 2](https://github.com/AminBlg/SimpleEnglish/blob/300432a9e4c473229a7049ab61b8ca2522d9214c/README.md#L34) · [Source 3](https://github.com/AminBlg/SimpleEnglish/blob/300432a9e4c473229a7049ab61b8ca2522d9214c/README.md#L86).

## [qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei)

Skill de réécriture en chinois simplifié qui supprime tics mécaniques et tournures de traduction tout en préservant faits, registre et voix d'origine.

- Catégorie : Révision stylistique, détemplatisation et contrôle qualité ; forme : Skill de réécriture en chinois simplifié.
- Périmètre d'application : Limité au polissage du chinois simplifié et au retrait des marqueurs IA ; ne gère ni planification longue ni continuité d'intrigue.
- État de maintenance : Commits sur les 90 derniers jours ; 20 commits sur 30 jours, 20 commits sur 90 jours.
- Licence : [MIT](https://github.com/LifelongLazyLearner/qu-ai-wei/blob/4ed6953883aa928997d1772dbf05a7ef5f6ecec4/LICENSE) ; Licence ouverte vérifiée. La LICENSE racine est MIT selon GitHub SPDX.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/LifelongLazyLearner/qu-ai-wei/blob/4ed6953883aa928997d1772dbf05a7ef5f6ecec4/README.md#L10).

## [STE80 Humanizer](https://github.com/Dodaios/ste80-humanizer)

Réécriture en deux passes : d'abord supprimer les 26 tics listés dans Signs of AI writing de Wikipédia, puis reconstruire les phrases vers l'anglais contrôlé ASD-STE100.

- Catégorie : Révision stylistique, détemplatisation et contrôle qualité ; forme : Skill de réécriture anglaise.
- Périmètre d'application : Vise le texte anglais courant (documentation, guides, e-mails, billets) et n'évalue pas la qualité romanesque ; l'auteur affirme que le but est la lisibilité, pas le contournement des détecteurs d'IA ; STE80 ne va qu'à 80 % vers ASD-STE100, car une conformité stricte interdit des mots courants comme may et should ; l'effet sur des manuscrits en chinois reste à vérifier séparément.
- État de maintenance : Commits sur les 90 derniers jours ; 2 commits sur 30 jours, 14 commits sur 90 jours.
- Licence : [MIT](https://github.com/Dodaios/ste80-humanizer/blob/dc94757522792c4af70371a81a01465a6079ec28/LICENSE) ; Licence ouverte vérifiée. La LICENSE racine est MIT ; la page Wikipédia derrière la liste des tics et les autres matériaux tiers suivent leurs propres conditions.
- Vérification fonctionnelle : 2026-11-26 ; [Source 1](https://github.com/Dodaios/ste80-humanizer/blob/dc94757522792c4af70371a81a01465a6079ec28/README.md#L9) · [Source 2](https://github.com/Dodaios/ste80-humanizer/blob/dc94757522792c4af70371a81a01465a6079ec28/README.md#L12) · [Source 3](https://github.com/Dodaios/ste80-humanizer/blob/dc94757522792c4af70371a81a01465a6079ec28/README.md#L24).

## [Humanizer-zh](https://github.com/op7418/Humanizer-zh)

Repère et corrige les tournures IA mécaniques ou vagues grâce à des règles adaptées au chinois.

- Catégorie : Révision stylistique, détemplatisation et contrôle qualité ; forme : Skill de lissage en chinois.
- Périmètre d'application : Règles de lissage générales ; ne remplacent pas l'intrigue ni la construction des personnages d'un roman.
- État de maintenance : Commits sur les 90 derniers jours ; 0 commits sur 30 jours, 1 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/op7418/Humanizer-zh/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/op7418/Humanizer-zh/blob/f4518a8eab97b8bfebc66a89d34320a89bef6930/README.md#L1).

## [maliang-deai](https://github.com/Deng-m1/maliang-deai)

Analyseur local de motifs d'écriture IA et vérificateur d'ancres Fact-Lock couvrant 5 domaines (dont l'isolation des dialogues de fiction), proposé en CLI Python, Agent Skill et serveur MCP autonome.

- Catégorie : Révision stylistique, détemplatisation et contrôle qualité ; forme : Agent Skill / CLI / serveur MCP.
- Périmètre d'application : Couvre fiction, articles, textes académiques, marketing et rédaction technique en ZH/EN/JA/KO ; l'analyse locale et la vérification Fact-Lock fonctionnent hors ligne sans clé, tandis que l'API cloud de réécriture chinoise reste optionnelle.
- État de maintenance : Commits sur les 90 derniers jours ; 8 commits sur 30 jours, 8 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/Deng-m1/maliang-deai/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; l'API cloud optionnelle de réécriture en chinois relève de conditions de service distinctes.
- Vérification fonctionnelle : 2026-12-20 ; [Source 1](https://github.com/Deng-m1/maliang-deai/blob/2f67321237349bdc5b08e034d40d69043db04aaf/README.md#L7).

## [qifeng-writing](https://github.com/Yuriloll/qifeng-writing)

Diagnostique les faits, la structure, la narration et la langue des posts et articles en chinois.

- Catégorie : Révision stylistique, détemplatisation et contrôle qualité ; forme : Skill d'écriture en chinois.
- Périmètre d'application : Les auteurs déclarent explicitement qu'un roman pur demande des méthodes dédiées ; conservé comme outil d'expression adjacent.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/Yuriloll/qifeng-writing/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/Yuriloll/qifeng-writing/blob/f73b4e9558a758d2e99480eb67c654d7b96a122f/README.md#L3).

## [llmlint](https://github.com/notnotype/llmlint)

Scanne les traces d'écriture par règles afin de fournir à la révision des problèmes localisables.

- Catégorie : Révision stylistique, détemplatisation et contrôle qualité ; forme : Vérificateur de règles de texte.
- Périmètre d'application : Une règle déclenchée est un indice de retouche, pas une identification fiable d'un auteur IA.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [AGPL-3.0](https://api.github.com/repos/notnotype/llmlint/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/notnotype/llmlint/blob/7b0e5a0ff50d25f2cc13c8fc303e9d6973ee673c/README.md#L1).

## [drama-skills](https://github.com/zenstory-ai/drama-skills)

Flux créatif autour du développement d'histoires, du scénario, des assets et du storyboard de mini-drames.

- Catégorie : Scénarios, adaptation en mini-drames et explications de films ; forme : Pack de Skills mini-drames.
- Périmètre d'application : N'est conservé que pour sa part liée à l'adaptation de romans ; les coûts de génération vidéo ne sont pas inclus dans l'outil textuel lui-même.
- État de maintenance : Commits sur les 90 derniers jours ; 29 commits sur 30 jours, 136 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/zenstory-ai/drama-skills/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/zenstory-ai/drama-skills/blob/c8f90a79032da8dd3deeec2da3abd2b063939fe5/README.md#L5).

## [shuohao-skills](https://github.com/eternityspring/shuohao-skills)

Sept skills de production de mini-drames : plans d'adaptation (novel-outline), bibles des personnages (novel-characters), bibles des décors et accessoires (novel-art), scénarios (novel-script), mise en place d'ouverture (novel-staging) et storyboards (novel-storyboard), plus character-refs, autonome, qui génère réellement les images de référence des personnages.

- Catégorie : Scénarios, adaptation en mini-drames et explications de films ; forme : Pack de Skills de production de mini-drames.
- Périmètre d'application : Les livrables s'arrêtent au texte prêt à tourner et aux packs de réglages ; rien ne rend de vidéo. Seule character-refs exige un modèle d'image (votre ComfyUI avec Qwen Image, la génération d'images locale de codex ou une clé OpenAI) ; les autres demandent Node 18+ et le quota de votre session courante, sans clé d'API. Les skills privilégient le chinois : novel-characters produit des fiches en chinois même à partir d'un roman anglais, et les rapports gardent une interface chinoise par défaut sauf avec --lang en. Le storyboard n'importe pas encore staging.json, il faut copier à la main les phrases de blocking d'ouverture dans le premier segment ; les segments sont plafonnés à 15 secondes par génération, avec des coupes de 2 à 5 secondes. L'assembleur d'une page ne couvre que les rapports outline, characters, art, script et storyboard, pas le rapport de staging ni la galerie de character-refs. install.sh installe les skills dans Claude Code et Codex par symlink. L'en-tête du README contient un lien de sponsor vers APIMart et les produits payants de l'auteur, Reelbench Studio et un mini-programme WeChat.
- État de maintenance : Commits sur les 90 derniers jours ; 3 commits sur 30 jours, 45 commits sur 90 jours.
- Licence : [Apache-2.0](https://github.com/eternityspring/shuohao-skills/blob/8af10e0ea1a550e4575666884f4deef780bf38ff/LICENSE) ; Licence ouverte vérifiée. La LICENSE racine est Apache-2.0 ; les corpus d'exemple, les médias des rapports et les modèles d'image tiers appelés par character-refs suivent leurs propres conditions.
- Vérification fonctionnelle : 2026-12-02 ; [Source 1](https://github.com/eternityspring/shuohao-skills/blob/8af10e0ea1a550e4575666884f4deef780bf38ff/README.md#L48) · [Source 2](https://github.com/eternityspring/shuohao-skills/blob/8af10e0ea1a550e4575666884f4deef780bf38ff/README.md#L98) · [Source 3](https://github.com/eternityspring/shuohao-skills/blob/8af10e0ea1a550e4575666884f4deef780bf38ff/README.md#L186) · [Source 4](https://github.com/eternityspring/shuohao-skills/blob/8af10e0ea1a550e4575666884f4deef780bf38ff/README.md#L188) · [Source 5](https://github.com/eternityspring/shuohao-skills/blob/8af10e0ea1a550e4575666884f4deef780bf38ff/README.md#L190).

## [Story Architect (starc)](https://github.com/story-apps/starc)

Suite professionnelle C++/Qt de l'équipe KIT Scenarist pour scénarios, romans et théâtre, avec cartes, planification et échanges Fountain et Final Draft.

- Catégorie : Scénarios, adaptation en mini-drames et explications de films ; forme : Application bureau multiplateforme scénario et roman.
- Périmètre d'application : Atelier d'écriture traditionnel multi-formats sans pipeline LLM intégré pour générer automatiquement un scénario.
- État de maintenance : Commits sur les 90 derniers jours ; 48 commits sur 30 jours, 137 commits sur 90 jours.
- Licence : [GPL-3.0](https://github.com/story-apps/starc/blob/1caa60f03b2f907ceaf3a9772b9f1596151eae10/LICENSE) ; Licence ouverte vérifiée. La LICENSE racine est GPL-3.0 selon GitHub SPDX ; binaires officiels et services optionnels suivent leurs propres règles.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/story-apps/starc/blob/1caa60f03b2f907ceaf3a9772b9f1596151eae10/README.md#L9).

## [screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills)

Ensemble de 27 skills au standard agentskills.io dédiées à l'écriture de scénario, séries TV et dramaturgie pour Claude Code et OpenAI Codex.

- Catégorie : Scénarios, adaptation en mini-drames et explications de films ; forme : Agent Skills de scénario et dramaturgie.
- Périmètre d'application : Fournit méthodologie et consignes au sein d'un agent hôte ; ne contient ni moteur vidéo ni générateur de storyboard.
- État de maintenance : Commits sur les 90 derniers jours ; 6 commits sur 30 jours, 8 commits sur 90 jours.
- Licence : [MIT](https://github.com/jtydhr88/screenwriting-skills/blob/81110874ee98d4415f86efb8310e06b0e778e2d9/LICENSE) ; Licence ouverte vérifiée. La LICENSE racine est MIT selon GitHub SPDX.
- Vérification fonctionnelle : 2026-12-01 ; [Source 1](https://github.com/jtydhr88/screenwriting-skills/blob/81110874ee98d4415f86efb8310e06b0e778e2d9/README.md#L5).

## [juben / ai-juben](https://github.com/VanGong1999/juben)

Assiste la conception de projets audiovisuels, l'écriture de scénarios et leur évaluation via des workflows d'agents spécialisés.

- Catégorie : Scénarios, adaptation en mini-drames et explications de films ; forme : Plateforme d'agents de scénario.
- Périmètre d'application : Correspondance avec ai-juben confirmée par l'utilisateur ; distinct du jeu d'enquête du même nom.
- État de maintenance : Commits sur les 90 derniers jours ; 4 commits sur 30 jours, 9 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/VanGong1999/juben/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/VanGong1999/juben/blob/5f56075fecbaa780d5158274f387332fc71de7f0/README.md#L1).

## [Narrator AI CLI Skill](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill)

Guide l'agent pour piloter un CLI de production d'explications vidéo de films et séries.

- Catégorie : Scénarios, adaptation en mini-drames et explications de films ; forme : Skill d'accompagnement CLI.
- Périmètre d'application : Documentation de Skill pour un outil de vidéo explicative, pas un générateur de romans longs originaux.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/NarratorAI-Studio/narrator-ai-cli-skill/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill/blob/4b17c6f2175bd532c92db778a847f8fb6bdd3177/README.md#L9).

## [ai-short-drama](https://github.com/Hao0321/ai-short-drama)

Conception d'intrigue et écriture de scénarios pour mini-drames par IA.

- Catégorie : Scénarios, adaptation en mini-drames et explications de films ; forme : Skill de scénarisation.
- Périmètre d'application : Les objectifs structurels du mini-drame diffèrent de la série web long format ; comparaison par groupes séparés.
- État de maintenance : Aucun commit depuis 91–365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [MIT](https://api.github.com/repos/Hao0321/ai-short-drama/license) ; Licence ouverte vérifiée. Identifiée par GitHub via SPDX ; les licences des modèles, données et ressources attachés se comptent séparément.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/Hao0321/ai-short-drama/blob/a1a00d3949fedd74edb6830a79d189a2c76920db/README.md#L1).

## [Longform Writing Bench](https://github.com/EQ-bench/longform-writing-bench)

Évalue la planification créative, la révision et la génération d'histoires courtes et moyennes des modèles.

- Catégorie : Outils d'évaluation de l'écriture créative ; forme : Recherche / outil d'évaluation.
- Périmètre d'application : Cadre d'évaluation, pas produit d'écriture ; les scores des modèles n'entrent pas dans les classements de maintenance de ce dépôt.
- État de maintenance : Aucun commit depuis plus de 365 jours ; 0 commits sur 30 jours, 0 commits sur 90 jours.
- Licence : [À vérifier](https://api.github.com/repos/EQ-bench/longform-writing-bench/license) ; Licence à vérifier. Aucune identification explicite de licence ouverte ; le manque de vérification est consigné.
- Vérification fonctionnelle : 2026-11-05 ; [Source 1](https://github.com/EQ-bench/longform-writing-bench/blob/34f60a028c3f973c19cde98dc5a9e8f9875a87e3/README.md#L3).
