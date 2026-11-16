---
title: Synthèse
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

# Synthèse du projet

Cette synthèse présente les principaux travaux réalisés dans le cadre de l'intégration de fonctionnalités de ChainForge dans PromptStudio et du développement d'un tableau de bord de suivi des expériences LLM. Elle complète le [suivi hebdomadaire](suivi.md) en mettant l'accent sur les choix structurants, les résultats obtenus et les limites restantes.

## 1. Études préliminaires

### Compréhension du problème

PromptStudio vise à structurer le cycle de conception, d'exécution et d'évaluation d'expériences réalisées avec des grands modèles de langage. ChainForge fournit déjà des mécanismes utiles pour construire des workflows, exécuter des prompts sur plusieurs modèles et comparer les résultats. Toutefois, ces mécanismes devaient être adaptés à l'architecture de PromptStudio afin de permettre des exécutions automatisées, extensibles et observables.

Le problème étudié ne concernait donc pas uniquement l'exécution d'un prompt. Il fallait également conserver la structure des workflows, gérer les différentes unités d'exécution, suivre les erreurs et les appels aux modèles, puis rendre la progression et les performances visibles dans une interface dédiée.

### Exploration du code l'existant

La première étape a consisté à analyser le code de PromptStudio et les composants hérités de ChainForge. Cette exploration a permis d'identifier les fonctions de conversion et d'exécution réutilisables, notamment `jsonToYml`, `execute_javascript`, `execute_python` et les fonctions de génération de code des évaluateurs.

L'analyse a également porté sur les différents types de nœuds et sur leur représentation dans la base de données. Elle a montré que les évaluateurs et les processeurs devaient être distingués dans le modèle de données, tout en conservant une représentation commune suffisante pour leur exécution dans le workflow.

### Choix techniques

Les décisions principales ont été les suivantes :

- réutiliser les mécanismes d'exécution de ChainForge lorsque cela était possible afin de limiter la duplication de code ;
- centraliser la conversion des configurations avant leur exécution ;
- traiter les Multi-Evaluators comme une structure récursive plutôt que comme une simple liste d'évaluateurs indépendants ;
- séparer les configurations spécialisées des évaluateurs LLM et Multi-Evaluator dans la base de données ;
- utiliser Server-Sent Events (SSE) pour diffuser la progression du backend vers le tableau de bord, puisque la communication nécessaire est principalement unidirectionnelle.

## 2. Réalisation

### Intégration des évaluateurs et processeurs

Les évaluateurs Simple et Python ont été intégrés dans PromptStudio. L'évaluateur Python s'appuie sur `execute_python`, qui exécute un script dans un sous-processus et échange les données au moyen d'une enveloppe JSON. L'évaluateur Simple génère du code JavaScript à l'aide de `createJSEvalCodeFor`, puis réutilise `execute_javascript` pour son exécution.

Plusieurs processeurs issus de ChainForge ont également été ajoutés. Le processeur Split utilise `splitText`, tandis que le processeur Python réutilise le mécanisme d'exécution déjà développé pour l'évaluateur Python. Le schéma de données a été adapté avec des champs optionnels comme `format` et `code`, ainsi qu'avec un énuméré propre aux types de processeurs.

### Évaluateurs LLM et Multi-Evaluator

Le pipeline `jsonToYml` a été étendu pour prendre en charge les évaluateurs LLM et Multi-Evaluator. Une première approche exécutait directement les évaluateurs enfants du Multi-Evaluator. Cette solution a ensuite été corrigée afin de représenter la structure de manière récursive.

La fonction `buildYmlNode` a été introduite pour isoler la construction des nœuds YAML, l'extraction des fichiers et le suivi des nœuds non utilisés. L'adaptateur `multievalChildToNodeFormat` permet de normaliser les configurations des évaluateurs enfants avant leur traitement.

La persistance a été complétée par les tables `Llm_evaluator`, `Multi_evaluator` et `Multi_evaluator_mapping`. Les évaluateurs LLM peuvent ainsi être résolus avec leur configuration complète avant l'appel à `queryLLM`, tandis que les liens entre un Multi-Evaluator et ses enfants sont conservés explicitement.

### Résolution des entrées et processeur Join

Le flux entre les jeux de données, les nœuds de données et les processeurs Split ou Join a été adapté afin de transmettre des entrées résolues plutôt que des valeurs contenant encore des marqueurs. La table `resolved_input` conserve ces valeurs et la colonne `resolved_input_id` permet de relier les résultats des processeurs à leurs entrées.

Le processeur Join regroupe les entrées selon les variables sélectionnées dans `selected_group_vars`. La première implémentation prend en charge le flux `Dataset -> Join Processor`. Les autres types de nœuds en amont ainsi qu'une traçabilité complète de toutes les entrées contributrices restent à développer.

### Support des variables et metavars

Les tests ont révélé que les variables et les metavars étaient déjà présentes dans `markerDict`, mais que leur distinction était perdue lors de la conversion. `jsonToYml` exporte désormais les métadonnées nécessaires et `worker.ts` construit séparément les dictionnaires `vars` et `meta` attendus par les évaluateurs.

Cette correction permet notamment au Simple Evaluator de générer des références correctes lorsque la valeur de comparaison provient d'une variable ou d'une metavariable.

### Tableau de bord de monitoring

Un frontend dédié a été initialisé avec Next.js, TypeScript et Tailwind CSS. Il communique avec le backend Express pour lire les données d'exécution et présente une page de monitoring centrée sur l'expérience sélectionnée.

Le backend expose des endpoints SSE et maintient un objet `ExperimentRunState` contenant notamment le nombre total de tâches, les requêtes complétées ou échouées, les tentatives, les jetons utilisés et l'état courant de l'expérience. Le module `runState.ts` crée, met à jour, persiste et observe ces états.

La page de monitoring comprend des cartes de métriques, des graphiques ECharts, la liste des modèles utilisés et des indicateurs de latence moyenne, P50, P95 et P99. Les métriques incluent également le nombre de requêtes, les jetons par requête, les requêtes par minute et les jetons par minute. Un mécanisme de throttling limite la fréquence d'envoi des snapshots SSE tout en conservant l'état le plus récent.

## 3. Évaluation

### Validation fonctionnelle

Les fonctionnalités intégrées ont été vérifiées à partir de flux d'exemple fournis par ChainForge. Ces flux couvrent plusieurs structures d'exécution et ont permis de comparer le comportement attendu avec celui de PromptStudio. Cette validation a notamment servi à tester les évaluateurs, les processeurs, les variables et les metavars.

Le calcul des jetons d'entrée a également été corrigé après l'identification d'un cas où il retournait toujours zéro. La cause était une vérification prématurée de `final_dataset_id`, qui est nul pour les nouvelles expériences. Le calcul repose désormais sur les données d'entrée disponibles plutôt que sur l'existence préalable d'un jeu de données final.

### Validation de l'infrastructure

L'application a été testée sur le serveur madagh du DIRO. Un tunnel a été utilisé pour rendre MySQL accessible depuis le cluster, ce qui a permis de vérifier le fonctionnement de l'application dans un environnement différent du poste local.

La communication entre le backend et le frontend a été vérifiée avec les endpoints SSE et les services frontend correspondants. Le tableau de bord reçoit les mises à jour de progression et peut afficher les métriques du run en cours. Le throttling a été ajouté pour éviter que des mises à jour trop fréquentes ne produisent un trafic et un traitement excessifs.

### Résultats et limites de l'évaluation

Les résultats montrent que les principaux flux d'évaluateurs et de processeurs peuvent être intégrés à l'architecture de PromptStudio et exécutés avec une structure récursive pour les Multi-Evaluators. Le tableau de bord fournit également une vue unifiée de la progression, des modèles, des tokens et de la latence.

La validation ne couvre toutefois pas tous les cas possibles. Le processeur Join est actuellement limité au flux `Dataset -> Join Processor`, et ses résultats sont associés à l'identifiant d'une seule entrée contributrice. Une validation plus large serait nécessaire pour les autres types de nœuds en amont et pour une traçabilité complète des entrées. Les semaines finales de la session ne sont pas documentées dans le rapport de référence et ne permettent donc pas de conclure à une validation supplémentaire.

## 4. Bilan

### Contributions et objectifs atteints

Le projet a permis d'intégrer plusieurs fonctionnalités importantes de ChainForge dans PromptStudio :

- les évaluateurs Simple, Python et LLM ;
- les processeurs Split, Python et une première version du processeur Join ;
- l'exécution récursive des Multi-Evaluators ;
- la gestion explicite des variables et metavars ;
- la résolution et la persistance des entrées des processeurs ;
- un tableau de bord de monitoring avec mises à jour SSE et métriques d'exécution.

Les objectifs liés à l'intégration backend et à la mise en place du suivi des expériences ont été largement atteints. Le frontend a été orienté vers une architecture en lecture seule, tandis que les opérations de persistance restent prises en charge par le backend.

### Forces et limites

La principale force de la solution est la réutilisation des mécanismes existants de ChainForge et leur adaptation progressive à l'architecture de PromptStudio. La séparation des configurations spécialisées et l'approche récursive des Multi-Evaluators rendent également le modèle plus clair et extensible. Enfin, l'état centralisé d'une expérience et la diffusion SSE donnent une meilleure visibilité sur les exécutions longues.

Les limites concernent principalement la couverture des cas complexes. Le support du Join doit être généralisé et sa traçabilité améliorée. Les scénarios de test pourraient aussi être élargis à davantage de combinaisons de nœuds, de modèles et de configurations. Enfin, le bilan des dernières semaines devra être complété lorsque les résultats correspondants seront disponibles.

### Apprentissages et prochaines étapes

Le projet a permis d'approfondir l'intégration d'un système existant, la conception d'un modèle de données pour des structures récursives, l'exécution de code dans plusieurs environnements et la mise en place d'une communication SSE. Il a également montré l'importance de valider les hypothèses d'architecture sur des flux représentatifs avant de généraliser une implémentation.

<!-- Les prochaines étapes pertinentes sont de prendre en charge les flux amont supplémentaires du processeur Join, de conserver la relation complète entre les entrées contributrices et les résultats, d'étendre les tests de non-régression et de poursuivre l'évaluation du tableau de bord sur des expériences plus importantes. -->
