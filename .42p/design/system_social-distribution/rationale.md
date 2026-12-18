# Diffusion éditoriale sur les réseaux — Capture

## Identité et finalité

**Changement :** `system_social-distribution`. Définir la diffusion d'articles du blog vers des communautés externes sans créer un second système éditorial ni automatiser les plateformes.

**R-directrice — Séparer connaissance, adaptation et conversation.** Le blog FR/EN demeure la publication canonique des articles. Chaque post externe est un contenu dérivé, adapté à son public et capable de nourrir une conversation sur sa plateforme. Un article peut être remis en lumière plusieurs fois si chaque nouvelle publication apporte un angle utile. La visibilité ne justifie pas, à elle seule, une publication.

**C-autorité.** L'auteur choisit les sujets, les angles, les canaux, les versions et le moment de diffusion. Les agents explorent, rédigent et contrôlent ; ils ne valident ni ne publient à sa place. La diffusion est **manuelle, par copier-coller**, sur tous les réseaux. Pas d'API sociale, de scheduler, de synchronisation ou de skill « campagne » multicanale.

## Contrats des formats

- **`devto_repost` — anglais, technique.** Republication substantielle et autonome d'un article pertinent pour le lectorat développeur ; renvoi et `canonical_url` vers l'article original **EN du blog** lorsqu'il s'agit bien d'une reprise de contenu. La pertinence technique prime : logiciel, architecture, outils, IA technique ; ni management ni IA conceptuelle ne déclenchent automatiquement un repost.
- **`devto_snack` — anglais, technique.** Publication autonome sur un angle circonscrit (garantie, choix, exemple, enseignement, évolution) ; renvoi vers le **repost dev.to**. Peut servir à la première diffusion ciblée ou remettre ce repost en lumière des semaines ou mois plus tard. Ne pas confondre son lien éditorial vers le repost et un `canonical_url` de republication.
- **`ln_snack` — français, professionnel.** Une idée utile en elle-même, contextualisée pour le réseau LinkedIn ; renvoi vers l'article **FR du blog**. Sert à la diffusion initiale et aux remises en lumière ultérieures, avec des angles distincts.

**C-temporalité.** Aucun canal obligatoire, aucune fréquence ni nombre de snacks imposés. Une même source peut susciter plusieurs adaptations, mais ni répétition promotionnelle ni transformation automatique ne constituent un motif éditorial.

**C-conversation.** Le blog ne propose pas de commentaires internes. La centralisation imposée des conversations par verrouillage des commentaires a été explorée puis écartée comme orientation recommandée : elle accroît la friction et peut réduire les interactions spontanées. **Orientation proposée, non décision explicite de l'auteur :** commentaires ouverts par défaut sur chaque publication ; verrouillage ponctuel possible. Les discussions restent propres aux communautés et aux posts.

## Rationale des publications dérivées

**C-unités-dérivées.** Un snack mérite sa propre exploration et une Capture de son intention, de son angle, de ses choix, de ses sources et de ses écarts éventuels avec l'article parent. La Capture de l'article apporte le contexte, pas une autorité sur les nouveaux choix. Ne pas inventer de prémisses, d'expériences ou d'assertions pour singulariser un post. Un repost fidèle peut ne nécessiter qu'une Capture minimale s'il n'introduit aucune décision nouvelle.

Ranger chaque adaptation dans un **sous-dossier** de l'unité de design de l'article :

```text
.42p/design/article_<slug>/social/
  <date_iso>_<devto|ln>_<repost|snack>/
    rationale.md
    post.md
```

`rationale.md` contient la Capture propre à l'adaptation ; `post.md`, le livrable destiné au réseau. Le plan et une trace de vérification restent facultatifs si leur matérialisation apporte une garantie utile. Distinguer identité de la sous-unité et date effective de diffusion ; résoudre une collision de noms sans changer l'identité du post déjà créé. Les adaptations sont du contenu dérivé, **ni des Captures parentes, ni des attestations de publication canonique**.

## Responsabilités minimales

**R-rédaction — Un skill rédactionnel commun** (nom proposé : `editorial-social`) pour les trois profils ; pas de skill par canal ni d'orchestrateur. À partir de l'article publié, de sa Capture et des décisions propres au post : explorer l'angle, capturer si nécessaire, rédiger et contrôler fidélité, cohérence avec les standards éditoriaux et la voix, preuves, liens et contraintes du format. Préparer **titre, texte, tags et paramètres** de saisie (notamment URL canonique si applicable). Livrer un texte prêt à copier-coller ; aucune opération sur la plateforme.

**R-médias — Portabilité du `devto_repost` (décision de l'auteur).** Conserver Mermaid et Recharts dans le blog canonique ; leur remplacement à la source n'est pas retenu. Lors de la préparation du repost, rasteriser à la demande les schémas et graphiques nécessaires en PNG à partir de leur rendu canonique publié. La conversion relève du profil `devto_repost` du skill rédactionnel commun ; elle ne constitue ni une réécriture du contenu canonique ni un mécanisme de publication sociale.

**C-pérennité.** Héberger les PNG dans `static/media/` du blog, servis par GitHub Pages et référencés par URL absolues dans le repost. Identifier les médias par empreinte de leur contenu ; conserver les médias publiés et l'immuabilité de leurs URL et de leurs octets. Un rendu modifié reçoit une nouvelle URL, sans invalider les références antérieures.

**C-fidélité-médias.** Contrôler la fidélité visuelle et sémantique du PNG au rendu publié, fournir une description alternative et renvoyer vers la version interactive canonique lorsque cela apporte une information utile.

**C-déploiement-médias.** La préparation des médias ne vaut pas autorisation de les exposer. Leur ajout est soumis au circuit de déploiement public existant : inspection du SHA cible incluant les ressources statiques, gate et autorisation explicite de l'auteur couvrant l'ensemble des changements publics, puis déploiement manuel. Les URL doivent être effectivement accessibles avant la republication manuelle. Aucune dérogation au gate ni automatisation de publication n'est introduite.

**R-discussion — Composant natif au blog.** Un bloc visuel « Discuter de cet article » en fin de page d'article, fidèle au style Docusaurus existant. Alimenté par une collection de **plateformes et URLs déclarées dans un fichier compagnon conventionnel**, partagé par les versions FR/EN et résolu par l'identité stable de l'article (voir Q-gate). Les valeurs de références peuvent être vides ; ne présenter que les références renseignées et masquer le bloc si le fichier est absent ou ne contient aucune référence renseignée. Ne pas limiter le modèle à LinkedIn et dev.to, ni importer de script ou de compteur social. Le bloc oriente vers des discussions existantes, sans mutualiser les commentaires ni énumérer automatiquement tous les snacks successifs.

**R-rattachement — Un second skill distinct** (nom proposé : `editorial-social-link`). Après **publication manuelle**, l'auteur fournit les URLs à référencer. L'agent les accepte comme valides, sans consultation du réseau ; il prépare exclusivement la création ou la mise à jour du fichier compagnon de l'article, sans modifier les versions FR/EN, frontmatters compris, ni les attestations éditoriales. Éviter les doublons, préserver les autres références et respecter les autorisations de modification et de déploiement du blog. Ce skill **ne publie pas sur les réseaux**.

## Séparation des cycles de vie et questions ouvertes

**Q-gate — Mise à jour des références sans altérer les garanties (résolu : option C, adoptée par l'auteur).** Les références de diffusion ont un cycle de vie indépendant du contenu éditorial. Les conserver dans un fichier compagnon conventionnel par article, rattaché à son identité stable existante et relevant du Code, non du Canon. Le fichier est commun aux versions FR/EN ; il ne nécessite pas de modification de leurs frontmatters. Une mise à jour des seules références préserve donc les empreintes des articles et l'applicabilité de leur PASS, sans révision éditoriale ni exclusion supplémentaire du calcul d'empreinte. Les options A (révision éditoriale complète) et B (traitement structurel du frontmatter, avec adaptation du contrat d'empreinte) ne sont pas retenues pour ce rattachement : elles modifient l'article là où une séparation des données suffit. Le contrat du gate éditorial reste inchangé. Le fichier compagnon et ses modifications restent soumis aux contrôles de build, au relevé des changements publics du SHA cible et à l'autorisation humaine de déploiement existante.

**Q-références — Contrat de présentation.** Le chemin, le format et le schéma extensible du fichier compagnon, le mécanisme de résolution par identité, les éventuelles règles de présentation par langue et la sélection des discussions mises en avant lorsque plusieurs posts existent sur une même plateforme restent à fixer. Le répertoire `src/data/social/` et un fichier JSON par identité sont des propositions d'implémentation, non des décisions adoptées. Orientation proposée : une publication de référence choisie par plateforme (repost dev.to et premier snack LinkedIn lorsqu'ils existent), sans interdire d'autres liens ni figer deux plateformes.

## Sources et état

- **S-auteur (primaire) :** échanges du 23 au 25 novembre 2026 sur stratégie de diffusion, formats, remise en lumière, conversation, rationale dédié, composant de discussion, publication manuelle et skill de rattachement ; pas de permalink de conversation disponible. Les options proposées par l'assistant sans adoption explicite restent qualifiées comme telles.
- **S-auteur-médias (primaire) :** décision explicite de l'auteur du 18 décembre 2026 pour la PR #39 : conservation de Mermaid/Recharts, conversion PNG à la demande au repost depuis le rendu publié, hébergement GitHub Pages, pérennité, fidélité et autorisation de déploiement existante.
- **S-auteur-rattachement (primaire) :** échange du 18 décembre 2026 sur Q-gate et adoption explicite de l'option C pour la PR #39 : fichier compagnon conventionnel lié par identifiant, valeurs vides admises, séparation du rattachement et du contenu éditorial. Pas de permalink de conversation disponible.
- **S-canon (dépôt) :** [AGENTS.md](../../../AGENTS.md), [standard éditorial](../../../standards/editorial.md), [voix](../../../standards/voice.md), [42p-capture](../../.agents/skills/42p-capture/SKILL.md), [rationale du workflow éditorial](../system_editorial-workflow/rationale.md), [contrat de normalisation](../../../scripts/publication/content.mts) et [gate](../../../scripts/publication/gate.mts).

**État :** stratégie capturée pour examen ; la stratégie de portabilité des médias et le rattachement par fichier compagnon (Q-gate, option C) sont adoptés par l'auteur ; les autres propositions restent qualifiées selon leur état propre. La Capture n'institue ni n'implémente le design. Aucun skill, composant, média, contrat de gate ou contenu social n'est créé par ce changement.
