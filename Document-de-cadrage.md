# Document de cadrage — Qu'est-ce qui fait gagner une partie de League of Legends chez les pros ?

*Visualisation interactive de données · Université Lyon 1 · M2 · 2026–2027*
*Groupe n° 13 : Jawhar Marzougui, Wajdi Hamdoun, Mostafa Harmoush*
*Dépôt : [\[lien GitHub\]](https://github.com/jawhar-marzougui/dataviz-lol-groupe13) · Site : [\[lien GitHub Pages\]](https://jawhar-marzougui.github.io/dataviz-lol-groupe13/)*

---

## 1. Problème abordé et besoin

League of Legends est le jeu le plus suivi de l'esport : une partie professionnelle oppose deux équipes de cinq joueurs pendant 30 à 35 minutes en moyenne. Commentateurs et spectateurs répètent souvent les mêmes idées : « l'équipe qui a l'avantage en or à 15 minutes gagne », « le premier Baron décide de la partie », « le côté bleu est avantagé ». Ces affirmations sont rarement vérifiées sur les données, et elles changent d'une ligue à l'autre et d'une saison à l'autre. Les sites de statistiques existants (gol.gg, Oracle's Elixir, Leaguepedia) publient des tableaux très complets, mais ils ne montrent ni comment une avance se construit au fil de la partie, ni quels objectifs pèsent vraiment sur la victoire. Notre projet répond à ce besoin : une visualisation interactive qui permet d'explorer, sur plusieurs milliers de parties professionnelles, **quels facteurs (avance en or, objectifs, côté, draft) sont associés à la victoire, à quel moment de la partie, et avec quelles différences entre ligues**.

*Précaution :* nos données sont observationnelles. Nous montrons des **associations**, pas des causes. Par exemple, l'équipe qui prend le premier Baron est souvent déjà en tête. La visualisation permettra donc de comparer les objectifs **à écart d'or égal**, pour séparer l'effet propre d'un objectif de l'avance qui existait déjà.

## 2. Public cible et tâches

**Public principal :** les spectateurs d'esport réguliers (fans des ligues LEC, LCK, LPL…) qui connaissent le jeu et veulent dépasser les idées reçues des commentateurs. **Public secondaire :** analystes amateurs et équipes semi-professionnelles qui préparent leurs matchs.

**Trois tâches que la visualisation permettra d'effectuer :**

1. **Mesurer à partir de quel écart d'or une partie devient « jouée ».** Exemple : « avec 3 000 pièces d'or d'avance à 15 minutes, quel est le taux de victoire, et est-il le même en LCK et en LEC ? »
2. **Comparer l'impact des objectifs neutres sur la victoire.** Exemple : « parmi le premier sang, la première tour, le premier dragon, les larves du Néant, le premier héraut, Atakhan, le premier Baron et l'âme du dragon, lequel est le plus associé à la victoire, y compris quand les deux équipes étaient à égalité d'or à 15 minutes ? »
3. **Identifier les parties où l'équipe en retard renverse la situation et ce qui les distingue.** Exemple : « dans quelle ligue les remontées sont-elles les plus fréquentes, et quels objectifs l'équipe en retard a-t-elle pris pour revenir ? »

**Tâche complémentaire — le rôle de la draft et des objets :** repérer les champions et les objets associés à la victoire. Exemple : « quels sont les champions les plus choisis ou bannis en LCK cette saison, et lesquels gagnent le plus souvent ? », ou « les équipes qui remontent jouent-elles plutôt des champions de fin de partie ? ».

**Pourquoi ces tâches :** elles correspondent aux trois questions que se pose un spectateur pendant un match : *qui mène et est-ce suffisant ?* (tâche 1), *quel objectif faut-il prendre ?* (tâche 2), *la partie peut-elle encore basculer ?* (tâche 3). La tâche complémentaire répond à une quatrième question, celle de la préparation du match : *quels champions et quels objets choisir ?* Elles s'appuient sur des colonnes disponibles et fiables dans nos données. Enfin, elles appellent trois vues différentes (temporelle, comparative, exploration de cas), ce qui justifie une visualisation interactive plutôt qu'un simple tableau.

## 3. Sources de données

| Source | Contenu | Intérêt principal | Limites |
|---|---|---|---|
| **Oracle's Elixir** (oracleselixir.com/tools/downloads) — **source principale** | Un CSV par année, une ligne par joueur et une par équipe pour chaque partie. Environ 160 colonnes : résultat, côté, champions, draft (picks et bans), premiers objectifs (`firstblood`, `firsttower`, `firstdragon`, `firstherald`, `firstbaron`), nombre de dragons et de Barons, écarts d'or, d'XP et de CS à 10, 15, 20 et 25 minutes (`golddiffat15`…). | Prêt à l'emploi, couvre la plupart des ligues majeures et mineures, colonnes stables d'une année à l'autre, très utilisé dans les projets d'analyse. | Fichiers volumineux (environ 100 Mo par an) : pré-traitement nécessaire. Données manquantes ou partielles pour certaines ligues (surtout LPL, où les données « at 10/15 » manquent souvent : colonne `datacompleteness`). Pas de série temporelle complète, seulement des instantanés à 10/15/20/25 min. Les objectifs changent selon la saison (larves du Néant depuis 2024, Atakhan en 2025) : les comparaisons entre années ne portent que sur les objectifs communs. |
| **Leaguepedia** (API Cargo, lol.fandom.com) | Résultats, tournois, picks et bans, informations sur les joueurs et les patchs, et surtout les **objets achetés** par chaque joueur en fin de partie (table `ScoreboardPlayers`). | Seule source accessible pour les **objets** (Oracle's Elixir n'en contient pas). Complète aussi les métadonnées (tournois, phases, patchs) et sert de vérification croisée. | API soumise à des limites de requêtes, schéma complexe, peu de statistiques en cours de partie. |
| **Data Dragon** (Riot Games) | Noms, icônes et classes des **champions** et des **objets** par patch (rôle du champion : tank, assassin, mage…). | Rend la vue draft lisible (icônes) et permet de regrouper les champions par classe. | Ne contient aucune donnée de match. |

**Fusion :** la base est Oracle's Elixir (lignes « équipe »), enrichie des icônes et classes Data Dragon (jointure sur le nom du champion ou de l'objet) et des objets de fin de partie issus de Leaguepedia (jointure sur ligue, date, équipes et joueur). Les **champions et les bans** viennent directement d'Oracle's Elixir (colonnes `champion`, `ban1` à `ban5`, lignes « joueur »).

**Périmètre retenu :** saisons 2023 à 2025 (et 2026 si le fichier est complet), en priorité les ligues majeures (LCK, LPL, LEC, LCS/LTA) et les compétitions internationales (MSI, Worlds). Nous filtrons sur `datacompleteness = complete` pour les vues qui utilisent les écarts d'or.

**Pré-traitement (Python / pandas) :** garder les lignes équipe pour les vues 1 à 3 et les lignes joueur pour la vue draft, supprimer les colonnes inutiles, calculer les variables dérivées (avance ou retard à 15 min, remontée = retard ≥ 1 500 or à 15 min puis victoire), et exporter des fichiers JSON/CSV agrégés et légers chargés par D3.

**Plan de secours :**
- Données LPL incomplètes → les exclure des vues temporelles et l'indiquer clairement dans l'interface.
- Oracle's Elixir indisponible → reconstruire les données à partir de l'API Leaguepedia.
- Objets Leaguepedia trop difficiles à joindre ou incomplets → la vue 4 se limite aux champions et aux bans (Oracle's Elixir), les objets deviennent une perspective.
- Fichiers trop lourds pour le navigateur → agréger côté Python (taux de victoire par tranche d'écart d'or, par ligue et par année) au lieu de charger les parties brutes.

## 4. Travaux connexes et inspirations

1. **[Oracle's Elixir](https://oracleselixir.com) et [gol.gg](https://gol.gg)** : sites de statistiques esport. *Points forts :* données complètes, filtres par ligue et par patch. *À améliorer :* surtout des tableaux, aucune vue qui relie l'état de la partie à la victoire.
2. **[Comeback Analysis in Professional League of Legends](https://mrevanngo.github.io/LOL-statistical-analysis)** : projet étudiant. *Points forts :* définition claire d'une remontée (retard ≥ 1 500 or à 15 min puis victoire), que nous reprenons. *À améliorer :* graphiques statiques, aucune interaction.
3. **[How predictable is snowballing?](https://naouyang.github.io/2022-league-of-legends-analysis)** et **[Does ADC Gold Lead Determine Victory?](https://philip-chen6.github.io/LOL-analysis/)** : projets universitaires sur les données 2022. *Points forts :* montrent le poids de l'écart d'or à 15 et 25 min. *À améliorer :* une seule année, une variable à la fois, pas de comparaison entre ligues.
4. **[Do et al., 2021 — Using Machine Learning to Predict Game Outcomes in League of Legends](https://arxiv.org/abs/2108.02799)** : article scientifique. *Points forts :* la prédiction s'améliore avec le temps de jeu ; écart d'or, kills et tours sont les variables clés. *À améliorer :* résultats en tableaux de métriques, peu accessibles à un spectateur.
5. **[Stats Tracking de LoL Esports / GRID](https://grid.gg/how-riot-games-and-grid-powered-fan-favourite-lol-esports-crystal-ball-with-official-data/)** (MSI 2026) : inspiration visuelle. *Points forts :* lecture immédiate de qui mène. *À améliorer :* un seul match à la fois, pas d'agrégation sur des milliers de parties.

## 5. Organisation du groupe

**Communication :**
- **Discord** : seul canal de communication du groupe (échanges, partage de fichiers, décisions).
- **GitHub** : issues pour suivre les tâches, branches par fonctionnalité et pull requests relues par un autre membre avant fusion, cahier d'avancement dans le Wiki.

**Sessions de travail hors séances (jusqu'à la soutenance du 12/01) :**
- Point hebdomadaire sur **Google Meet chaque mercredi** : avancement, blocages, répartition de la semaine suivante.
- Une répétition de la soutenance la semaine du 5/01.

**Répartition des rôles :** comme demandé, **chaque membre contribue au code et à la conception**. Chacun code au moins une vue D3 et participe aux choix d'encodage et aux esquisses, décidés ensemble lors du point du mercredi. Les rôles ci-dessous indiquent seulement qui pilote chaque partie.

| Membre | Code | Conception | Pilote aussi |
|---|---|---|---|
| Jawhar Marzougui | Pré-traitement Python, vue 1 (écart d'or → victoire) | Encodage de la vue 1, choix des tranches d'or | Nettoyage des données |
| Wajdi Hamdoun | Vue 2 (objectifs), filtres et liens entre vues | Encodage de la vue 2, interactions | Développement D3 |
| Mostafa Harmoush | Vue 3 (remontées), vue 4 (draft et objets), intégration de la page | Cohérence visuelle (couleurs, mise en page) | Documentation et README |

**Travaux principaux et planning :**

| Période | Travaux | Responsable principal |
|---|---|---|
| 8/12 → 15/12 | Téléchargement et nettoyage des CSV Oracle's Elixir, exports JSON agrégés ; squelette du site D3 et déploiement GitHub Pages | Jawhar / Wajdi |
| 15/12 → 23/12 | Vue 1 (écart d'or → victoire) et vue 2 (objectifs), filtres globaux | Jawhar / Wajdi |
| 23/12 → 06/01 | Vue 3 (remontées), vue 4 (draft et objets : récupération Leaguepedia, icônes Data Dragon), liens entre vues, design | Mostafa / Wajdi / Jawhar |
| 06/01 → 12/01 | Corrections après retours, README, répétition de la soutenance | Tous |
| 12/01 → 23/01 | Finitions, cahier d'avancement, rendu final | Tous |

**Risques identifiés :** volume des CSV (traité par l'agrégation en Python), données LPL incomplètes (exclusion signalée dans l'interface), complexité des liens entre vues (prévue en dernier, la visualisation reste utilisable sans eux).

**Choix techniques :** D3.js v7 (aucun framework lourd, pour garder la maîtrise de l'encodage), pré-traitement en Python (pandas), données servies en JSON/CSV statiques, hébergement sur GitHub Pages.

## 6. Esquisses initiales

<img width="1800" height="1500" alt="Esquisse-vues-groupe13" src="https://github.com/user-attachments/assets/218d22dd-81ec-490d-8c9b-07f72f851997" />

**Encodages visuels envisagés :**
- **Vue 1** (tâche 1) : courbes du taux de victoire selon l'écart d'or, réparti en tranches de 1 000 or. Position = taux de victoire, une couleur par ligue, ligne de référence à 50 %. Un curseur choisit la minute (10/15/20/25) et une transition animée montre la courbe qui se raidit au fil de la partie.
- **Vue 2** (tâche 2) : barres horizontales triées par taux de victoire de l'équipe qui obtient l'objectif, avec intervalle de confiance. Le choix d'une ligue réordonne les barres avec une transition. Un bouton « à écart d'or égal » ne garde que les parties serrées à 15 min (±1 000 or), pour isoler l'effet de l'objectif.
- **Vue 3** (tâche 3) : nuage de points des parties (une partie = un point), couleur = victoire ou défaite, quadrant des remontées surligné, détails au survol (équipes, draft des deux équipes avec icônes des champions, objectifs pris). Une sélection au lasso ou au pinceau met à jour la vue 2 pour montrer quels objectifs les équipes en remontée ont pris.
- **Vue 4 — Draft et objets** (tâche complémentaire) : grille d'icônes de champions, taille = nombre de picks et bans, couleur = taux de victoire (échelle divergente centrée sur 50 %), regroupement par classe. Au clic sur un champion : son taux de victoire selon l'écart d'or à 15 min et ses objets les plus achetés. Une sélection de parties dans la vue 3 met à jour la grille (par exemple, les champions des équipes qui remontent).
- **Liens entre vues :** les filtres globaux (ligue, année, côté) s'appliquent à toutes les vues, et une sélection dans une vue met en évidence les mêmes parties dans les autres.

**Priorités :** les vues 1 à 3 forment le cœur du projet. La vue 4 est développée ensuite ; si le temps manque, elle se limite aux champions et aux bans, sans les objets.

---
