Le dépôt actuel contient déjà plusieurs mécanismes intéressants qu'il faut préserver : catalogue d'outils avec schémas JSON, validation locale, politique de protection déterministe, approbation humaine, snapshot de cible, persistance des conversations et compaction.

Le principal enjeu n'est donc pas de reconstruire l'agent, mais de réduire le coût de chaque cycle LLM ↔ outils, la quantité de contexte injectée et le nombre d'opérations RPC nécessaires à une investigation.

J'ai notamment vérifié quatre points importants dans l'implémentation documentée :

- Le `ToolGateway` récupère et compare le contexte matériel avant chaque opération, puis réévalue le plan complet. Les opérations sont exécutées séquentiellement sous un verrou par gateway. [Contrat ToolGateway](<https://github.com/h2lab/silicore-toolkit/blob/main/doc/llm.md?utm_source=chatgpt.com>).
- L'`AuditContext` peut contenir jusqu'à 1024 périphériques SVD, avec leurs adresses et nombres de registres. Ce contexte est transmis au provider lors de l'ouverture de session. [Contrat AuditContext](<https://github.com/h2lab/silicore-toolkit/blob/main/doc/llm.md?utm_source=chatgpt.com>).
- Les résultats des outils sont limités à 64 KiB, mais les réponses Knowledge disposent également d'une limite de 24 KiB. Ce sont des limites de sécurité, pas des objectifs de taille habituelle.
- Le provider OpenCode rejoue le snapshot, l'audit context, les outils et l'historique à chaque génération, alors que les autres providers peuvent conserver leur conversation côté serveur. Cela rend la réduction du contexte particulièrement importante pour OpenCode. [Contrats des providers](<https://github.com/h2lab/silicore-toolkit/blob/main/doc/llm.md?utm_source=chatgpt.com>).

Le plan ci-dessous est volontairement limité à `silicore-toolkit` : aucune modification de `silicore-knowledge`, de son API ou de son moteur RAG n'est demandée.

Écriture

# Plan d'optimisation de Silicore Toolkit

## Orchestration LLM, Tool Gateway, commandes composites et gestion du contexte

**Dépôt concerné :** [https://github.com/h2lab/silicore-toolkit](<https://github.com/h2lab/silicore-toolkit>)\
**Périmètre exclusif :** ce dépôt, ses modules Python, ses tests, sa documentation et ses interfaces internes.

**Objectif principal :** réduire la latence des sessions LLM, minimiser le volume de contexte transmis au modèle et optimiser l'exécution des chaînes d'outils, sans dégrader la sécurité des opérations sur les équipements embarqués.

---

# 1\. Contexte et diagnostic

## 1.1. Architecture actuelle

Le projet expose un agent LLM intégré au dashboard Silicore Toolkit.

L'architecture comprend :

- `silicore_dashboard.llm` : contrats, providers, catalogue d'outils, gateway et orchestrateur.
- `silicore_dashboard.audit` : collecte du contexte projet et des informations de diagnostic.
- `silicore_dashboard.llm.context` : récupération et validation du snapshot de la cible.
- `silicore_dashboard.llm.tools` : catalogue et validation des outils.
- `silicore_dashboard.llm.gateway` : validation, politique de protection et exécution des opérations.
- `silicore_dashboard.llm.policy` : politique de protection déterministe.
- `silicore_dashboard.llm.approval` : gestion des approbations humaines.
- `silicore_dashboard.llm.recollection` : reconstruction d'un contexte compact à partir de l'historique.
- `silicore_dashboard.llm.store` : persistance SQLite des conversations.
- Les adaptateurs providers : OpenAI-compatible, GitHub Copilot et OpenCode V2.

L'objectif est de conserver cette séparation des responsabilités.

Ne pas remplacer l'architecture par un framework agentique supplémentaire.

## 1.2. Bottlenecks identifiés

Les points suivants doivent être étudiés en priorité.

### A. Initialisation et construction du contexte

L'ouverture d'une session nécessite :

1. Vérification du provider.
2. Récupération du snapshot `target.context`.
3. Rafraîchissement de l'`AuditContext`.
4. Collecte des informations projet, RTOS, exécution, cœurs, SVD et serveur.
5. Masquage des informations sensibles.
6. Construction du contexte provider.
7. Transmission du catalogue d'outils.
8. Création de la conversation.
9. Initialisation du gateway et de l'orchestrateur.

Le contexte d'audit peut être volumineux, notamment avec un SVD comportant de nombreux périphériques.

L'objectif est de réduire le coût de collecte, de construction et de transmission du contexte.

### B. Catalogue d'outils trop important

Le catalogue expose actuellement plusieurs outils spécialisés :

- `target_context`
- `target_status`
- `target_cores`
- `target_core`
- `target_select_core`
- `svd_peripherals`
- `toolkit_commands`
- `toolkit_help`
- `register_names`
- `register_values`
- `memory_read`
- `toolkit_command`
- `gdb_command`
- `ocd_command`
- `mi_command`
- `knowledge_search`
- `knowledge_get_document`
- `knowledge_get_section`
- `read`
- `glob`
- `grep`
- Et les outils workspace.

Ce catalogue représente un coût de contexte et de décision pour le LLM.

Il faut étudier une réduction du nombre de définitions présentées au modèle, sans supprimer les capacités existantes.

### C. Exécution séquentielle des opérations

Le `ToolGateway.execute()` :

- Valide toutes les opérations.
- Construit un plan normalisé.
- Vérifie le snapshot cible.
- Évalue la politique.
- Demande éventuellement une approbation.
- Rafraîchit le contexte avant chaque opération.
- Réévalue la politique.
- Exécute les appels séquentiellement sous un verrou.

Le contrôle de sécurité est pertinent, mais certaines vérifications peuvent être coûteuses et redondantes.

### D. Multiplication des allers-retours

Une investigation peut nécessiter plusieurs générations successives :

text

```text
LLM
  -> target_status
  <- résultat

LLM
  -> svd_peripherals
  <- résultat

LLM
  -> register_names
  <- résultat

LLM
  -> register_values
  <- résultat

LLM
  -> source_search
  <- résultat

LLM
  -> diagnostic
```

Chaque round implique un coût de génération du modèle.

Le modèle doit être encouragé à proposer des plans complets lorsque les dépendances sont connues.

### E. Gestion du contexte et compaction

Le mécanisme actuel de continuation utilise une limite de caractères.

La recollection est limitée à 12 000 caractères, avec des entrées individuelles limitées à 600 caractères.

Ce mécanisme constitue une bonne base, mais il faut améliorer la sélection et la représentation des observations conservées.

Le nombre de caractères n'est pas une mesure fiable du coût réel en tokens.

Il faut également distinguer :

- Le contexte système.
- Le contexte d'audit.
- Les définitions d'outils.
- L'historique conversationnel.
- Les appels d'outils.
- Les résultats d'outils.
- Les observations matérielles.
- La recollection.

### F. Différences entre providers

Les comportements ne sont pas équivalents :

- OpenAI-compatible et Copilot utilisent leurs mécanismes de conversation respectifs.
- OpenCode reconstruit son prompt avec le snapshot, l'audit context, les outils et l'historique à chaque génération.
- Les capacités de streaming et de gestion des tool calls diffèrent.

Les optimisations doivent donc être provider-neutral lorsque possible, avec des adaptations spécifiques lorsque nécessaire.

---

# 2\. Phase 0 — Audit approfondi et profiling

**Priorité : P0 — Obligatoire avant toute refonte.**

Ne pas commencer par modifier le code.

Il faut d'abord établir une mesure de référence.

## 2.1. Audit des modules

Inspecter intégralement :

text

```text
src/silicore_dashboard/
    llm/
        contracts.py
        context.py
        tools.py
        gateway.py
        policy.py
        approval.py
        orchestrator.py
        controller.py
        recollection.py
        store.py
        providers/
    audit/
```

Les noms exacts et l'organisation des adaptateurs doivent être confirmés dans le dépôt.

Inspecter également :

text

```text
tests/
tests_client/
doc/
pyproject.toml
tox.ini
AGENTS.md
```

Examiner en priorité les tests client et les scénarios d'audit simulés.

## 2.2. Cartographie des flux

Produire un diagramme détaillé des flux suivants :

1. Ouverture de session.
2. Envoi d'un prompt.
3. Génération LLM.
4. Réception des tool calls.
5. Validation du plan.
6. Approbation humaine.
7. Exécution gateway.
8. Collecte des résultats.
9. Transmission au LLM.
10. Continuation et compaction.
11. Reprise d'une session persistée.

Pour chaque étape, identifier :

- Fonction responsable.
- Appels réseau.
- Accès GDB/RPC.
- Accès SQLite.
- Traitements CPU.
- Sérialisations JSON.
- Copie de données.
- Éventuelles opérations synchrones dans un environnement asynchrone.

## 2.3. Instrumentation temporelle

Ajouter des métriques horodatées.

### Session

| Mesure | Description |
| --- | --- |
| Provider status | Durée de vérification |
| Target context | Durée de récupération |
| Audit refresh | Durée de collecte |
| Audit masking | Durée |
| Tool schema construction | Durée |
| Provider open session | Durée |
| Initial prompt | Nombre de caractères et tokens |
| Total initialization | Durée globale |

### Génération LLM

| Mesure | Description |
| --- | --- |
| Prompt size | Tokens d'entrée |
| TTFT | Temps avant premier token |
| Prefill | Tokens/s |
| Decode | Tokens/s |
| Output tokens | Nombre de tokens générés |
| Tool calls | Nombre de propositions |
| Round count | Nombre de générations |

### Gateway

| Mesure | Description |
| --- | --- |
| Plan validation | Durée |
| Snapshot fetch | Durée |
| Policy assessment | Durée |
| Approval wait | Durée |
| RPC dispatch | Durée |
| RPC response | Durée |
| Result serialization | Durée |
| Total gateway | Durée |

Distinguer le temps d'attente de l'approbation humaine du temps réellement consommé par l'application.

### Contexte

Mesurer séparément :

- Audit context brut.
- Audit context masqué.
- Snapshot cible.
- Définitions d'outils.
- Historique.
- Recollection.
- Résultats des outils.
- Taille totale de chaque prompt.

Ajouter une estimation des tokens par composant.

Si le tokenizer exact du provider est indisponible, utiliser une estimation documentée et ne jamais présenter cette estimation comme une mesure exacte.

## 2.4. Benchmarks initiaux

Construire les scénarios suivants :

1. Ouverture d'une session sans projet.
2. Ouverture avec projet Camelot.
3. Ouverture avec projet Zephyr.
4. Ouverture avec SVD volumineux.
5. Lecture d'un registre.
6. Inspection complète d'un périphérique.
7. Recherche dans les sources.
8. Recherche documentaire.
9. Plan contenant cinq opérations indépendantes.
10. Plan contenant cinq opérations dépendantes.
11. Continuation après plusieurs rounds.
12. Compaction et reprise.

Mesurer les résultats avec au moins dix répétitions lorsque possible.

Séparer les conditions à froid et à chaud.

**Livrable :** `doc/performance-baseline.md`.

---

# 3\. Phase 1 — Optimisation de l'initialisation et de l'AuditContext

**Priorité : P1 — Impact potentiellement très élevé.**

L'objectif est de réduire fortement le temps de démarrage d'une session et la quantité d'informations injectées au LLM.

## 3.1. Séparer AuditContext et AgentContext

Aujourd'hui, l'`AuditContext` rassemble des informations utiles pour l'audit et le raisonnement du modèle.

Ces deux besoins ne sont pas identiques.

Introduire une représentation spécifique :

python

```python
AgentContext
```

L'`AuditContext` reste complet pour :

- L'affichage.
- L'audit.
- La persistance.
- L'export.
- La traçabilité.

L'`AgentContext` représente uniquement les informations nécessaires au LLM.

Il est dérivé de l'`AuditContext`, avec une politique de sélection explicite.

Ne pas modifier le contenu historique de l'`AuditContext`.

## 3.2. Créer trois niveaux de contexte

### Niveau 1 : contexte initial

Contexte systématiquement fourni au modèle :

text

```text
TARGET
- MCU
- Revision
- Architecture
- Core sélectionné
- Transport
- OCD
- Memory map synthétique

PROJECT
- Type RTOS
- Nom
- Version
- Identité du firmware
- Disponibilité des sources

CAPABILITIES
- GDB
- OCD
- SVD
- Source access
- Knowledge
```

Les informations inconnues doivent conserver leur statut explicite.

Ne jamais remplacer une information inconnue par une valeur supposée.

### Niveau 2 : contexte spécialisé

Récupération à la demande :

- Inventaire détaillé des périphériques.
- Informations RTOS détaillées.
- Liste des tâches.
- Cartographie mémoire détaillée.
- Informations sur les cœurs secondaires.
- Informations sur les composants du projet.

### Niveau 3 : observations

Récupération par les outils :

- Valeurs des registres.
- Dumps mémoire.
- Résultats GDB.
- Sources.
- Documentation.
- Traces.
- Rapports d'analyse.

## 3.3. Réduire le contenu SVD initial

Le SVD peut comporter jusqu'à 1024 périphériques dans l'`AuditContext`.

Ne pas transmettre systématiquement l'ensemble de cette liste au modèle.

Remplacer cette représentation par :

json

```json
{
  "svd": {
    "available": true,
    "device": "STM32H743",
    "peripheral_count": 1024,
    "truncated": false,
    "lookup_available": true
  }
}
```

La valeur `peripheral_count` est illustrative.

L'accès détaillé doit être réalisé par un outil spécialisé.

Il faut conserver les noms des périphériques lorsqu'ils sont réellement nécessaires au raisonnement initial.

Évaluer notamment l'intérêt de transmettre un petit inventaire des périphériques principaux, plutôt que l'ensemble du SVD.

## 3.4. Réduire les informations de projet

Ne pas injecter dans le prompt :

- Tous les chemins de fichiers.
- Tous les artefacts transférés.
- Toutes les tailles.
- Tous les SHA-256.
- Tous les composants détaillés.
- Les informations redondantes avec le snapshot cible.

Conserver ces données dans l'`AuditContext` complet.

Pour le LLM, privilégier :

text

```text
Project: firmware_controller
RTOS: Zephyr
Version: 2.4.1
ELF: available
Sources: available
Source access: enabled
```

Les détails peuvent être récupérés à la demande.

## 3.5. Paralléliser la collecte

L'`AuditContextManager.refresh()` réalise déjà certaines collectes en parallèle.

Auditer précisément cette implémentation.

Identifier les éventuelles dépendances et les appels RPC qui pourraient être regroupés.

Ne pas lancer plusieurs appels concurrents vers un même backend GDB si celui-ci ne garantit pas leur sûreté.

## 3.6. Séparer audit complet et refresh léger

Introduire deux opérations :

python

```python
refresh_full()
refresh_light()
```

`refresh_full()` :

- Collecte toutes les informations.
- Produit un contexte d'audit complet.
- Destiné à l'export et à l'audit explicite.

`refresh_light()` :

- Collecte uniquement les informations nécessaires à l'agent.
- Évite les inventaires volumineux.
- Réutilise les informations connues lorsqu'elles restent valides.

La fraîcheur des informations doit être explicite.

Ne jamais réutiliser silencieusement un snapshot périmé pour autoriser une opération matérielle.

---

# 4\. Phase 2 — Optimisation du catalogue d'outils

**Priorité : P1 — Réduction du contexte système et amélioration de la sélection des outils.**

## 4.1. Réduire les outils présentés au modèle

Créer un catalogue logique réduit, organisé par capacités.

Proposition :

text

```text
target_overview
target_inspect
target_read
target_command

source_search
source_read

knowledge_search
knowledge_read
```

Les noms sont indicatifs.

Les outils spécialisés existants peuvent rester disponibles en interne.

L'objectif est de réduire la quantité de définitions et la complexité du choix pour le modèle.

## 4.2. Regrouper les opérations de lecture

Exemple :

Au lieu de proposer séparément :

text

```text
svd_peripherals
register_names
register_values
memory_read
```

Introduire une opération de haut niveau :

python

```python
target_inspect(
    peripheral: str | None = None,
    registers: list[str] | None = None,
    include_values: bool = False,
    include_fields: bool = True,
)
```

Cette opération doit :

1. Identifier le périphérique dans les informations SVD disponibles.
2. Valider les noms des registres.
3. Récupérer leurs définitions.
4. Récupérer les valeurs uniquement si demandé et autorisé.
5. Retourner un résultat structuré.

Ne pas rendre obligatoire la lecture des valeurs matérielles.

La lecture de MMIO peut avoir des effets de bord. La politique de protection doit continuer à s'appliquer.

## 4.3. Introduire un outil target\_overview

Créer une opération permettant de récupérer un état synthétique de la cible :

python

```python
target_overview()
```

Résultat :

json

```json
{
  "target": {},
  "execution": {},
  "cores": [],
  "debug": {},
  "memory_summary": {},
  "capabilities": {}
}
```

Cette opération doit réutiliser les informations déjà disponibles.

Ne pas provoquer une nouvelle découverte matérielle.

Ne pas effectuer de lecture mémoire ou MMIO implicite.

## 4.4. Conserver les outils spécialisés en interne

Le regroupement des outils ne doit pas imposer la suppression de toutes les fonctions existantes.

Les fonctions internes peuvent continuer à être utilisées par les outils composites.

Cela limite les régressions et conserve la modularité.

## 4.5. Catalogue dynamique par capacité

Étudier une génération du catalogue en fonction des capacités disponibles :

- Projet chargé ou non.
- Sources autorisées ou non.
- SVD disponible ou non.
- Knowledge activé ou non.
- Transport et capacités de la cible.

Un outil indisponible ne doit pas être annoncé au modèle.

Toutefois, éviter de reconstruire le catalogue à chaque round.

Le catalogue doit rester stable pendant une session, sauf changement explicite de capacités entraînant une nouvelle session ou un mécanisme de versionnement maîtrisé.

---

# 5\. Phase 3 — Introduction des commandes composites

**Priorité : P1 — Réduction des appels LLM et RPC.**

C'est un des chantiers les plus importants.

## 5.1. Objectif

Permettre au modèle de demander une opération logique complète plutôt qu'une succession d'appels unitaires.

Le backend réalise les opérations internes nécessaires et renvoie un résultat agrégé.

Les commandes composites doivent être déterministes, bornées et structurées.

## 5.2. Composite : inspect\_peripheral

Proposition :

python

```python
inspect_peripheral(
    peripheral: str,
    registers: list[str] | None = None,
    include_values: bool = False,
    include_fields: bool = True,
)
```

Fonctionnement :

1. Recherche du périphérique dans le SVD.
2. Récupération de sa définition.
3. Sélection des registres.
4. Récupération des valeurs si nécessaire.
5. Décodage des champs.
6. Construction du résultat.

Ne pas lire automatiquement tous les registres d'un périphérique.

Limiter le nombre de registres et la taille de la réponse.

Les lectures matérielles restent soumises à la politique.

## 5.3. Composite : inspect\_core

Proposition :

python

```python
inspect_core(
    include_register_names: bool = True,
    include_register_values: bool = False,
)
```

Objectif :

Regrouper les informations relatives au cœur sélectionné.

La lecture des valeurs doit rester distincte de la récupération des noms et métadonnées.

## 5.4. Composite : inspect\_fault

Proposition :

python

```python
inspect_fault(
    include_status: bool = True,
    include_stack: bool = False,
    include_decoded_info: bool = True,
)
```

L'opération doit exploiter les fonctionnalités de diagnostic déjà présentes dans pyGdbToolkit.

Éviter de réimplémenter dans le dashboard des analyses déjà disponibles sous forme de commandes toolkit.

Toute lecture matérielle nécessaire doit être explicitement déclarée dans le plan et soumise aux contrôles appropriés.

## 5.5. Composite : inspect\_project

Proposition :

python

```python
inspect_project(
    component: str | None = None,
    include_sources: bool = False,
    include_build_info: bool = True,
)
```

Objectif :

Réunir les informations déjà connues du projet et les capacités d'exploration des sources.

Ne pas transmettre automatiquement les fichiers sources.

Le modèle doit pouvoir demander une exploration ciblée.

## 5.6. Composite : inspect\_rtos

Proposition :

python

```python
inspect_rtos(
    include_tasks: bool = True,
    include_details: bool = False,
)
```

Utiliser les fonctionnalités existantes de diagnostic RTOS.

Ne pas interroger inutilement plusieurs fois le serveur pour récupérer des informations déjà disponibles.

## 5.7. Exigences communes

Chaque commande composite doit :

- Posséder un schéma JSON strict.
- Avoir une liste d'effets connue localement.
- Posséder un timeout.
- Avoir une taille maximale de résultat.
- Produire des résultats structurés.
- Identifier les opérations réellement effectuées.
- Distinguer les informations indisponibles des erreurs.
- Préserver les identifiants de corrélation.
- Ne pas contourner la politique d'approbation.

Les opérations composites ne doivent pas devenir des commandes GDB arbitraires déguisées.

---

# 6\. Phase 4 — Refonte du ToolGateway

**Priorité : P1 — Impact élevé sur les chaînes multi-outils.**

Le gateway doit conserver son rôle central de sécurité.

L'objectif est de réduire les opérations redondantes tout en conservant les garanties existantes.

## 6.1. Séparer préparation et exécution

Créer une séparation claire :

text

```text
ToolGateway
    |
    +-- prepare_plan()
    |
    +-- assess_plan()
    |
    +-- request_approval()
    |
    +-- execute_plan()
    |
    +-- collect_results()
```

Chaque étape doit être testable indépendamment.

## 6.2. Éviter les refresh redondants

Aujourd'hui, chaque opération déclenche une récupération du contexte cible et une réévaluation du plan.

Étudier une stratégie de validation par lot.

Proposition :

1. Récupérer un snapshot frais.
2. Normaliser et valider toutes les opérations.
3. Évaluer le plan complet.
4. Demander l'approbation si nécessaire.
5. Construire les groupes d'opérations compatibles.
6. Exécuter le plan avec contrôles de cohérence adaptés.
7. Rafraîchir le contexte lorsque nécessaire.
8. Vérifier l'état final si nécessaire.

Ne pas supprimer les contrôles de cohérence.

Ne pas considérer qu'une validation initiale autorise automatiquement toute la chaîne.

## 6.3. Introduire une classification des effets

Chaque outil doit déclarer une classification locale de ses effets.

Exemple :

python

```python
class ActionEffect:
    OBSERVE_METADATA = ...
    READ_MEMORY = ...
    READ_MMIO = ...
    CHANGE_SELECTION = ...
    EXECUTION_CONTROL = ...
    PERSISTENT_WRITE = ...
    UNKNOWN = ...
```

Les catégories doivent être adaptées aux contrats existants plutôt que de créer inutilement une seconde taxonomie.

Les effets réels doivent être déterminés par le catalogue et non par le modèle.

Un modèle ne peut pas transformer une opération dangereuse en opération sûre en modifiant son champ `effects`.

## 6.4. Validation par groupe

Les opérations peuvent être regroupées lorsque :

- Elles utilisent le même snapshot.
- Elles ne modifient pas le contexte.
- Leurs effets sont compatibles.
- Leur exécution parallèle ou groupée est explicitement supportée.

Un changement de cœur, un reset, un halt, un resume ou une autre modification de l'état d'exécution invalide le contexte concerné.

Après une telle opération :

- Interrompre le groupe courant.
- Rafraîchir le contexte.
- Réévaluer la suite.
- Demander une nouvelle approbation si nécessaire.

## 6.5. Éviter les verrous trop larges

Le verrou actuel protège l'exécution par gateway.

Étudier sa granularité.

Distinguer :

- Protection d'une session agent.
- Protection d'un plan.
- Protection d'un transport GDB/OCD.
- Protection des opérations matérielles.

Ne pas supprimer le verrou sans avoir vérifié le modèle de concurrence des transports.

Plusieurs sessions dashboard peuvent également partager une cible.

Un verrou local à une gateway ne garantit pas l'atomicité avec d'autres clients.

Ne jamais présenter un simple verrou Python comme une protection globale du matériel.

---

# 7\. Phase 5 — Scheduler et parallélisme contrôlé

**Priorité : P1/P2.**

L'objectif est de paralléliser uniquement les opérations indépendantes.

## 7.1. Introduire une représentation de dépendances

Le plan proposé par le modèle peut être transformé en graphe de dépendances.

Exemple :

text

```text
target_overview
       |
       +--> source_search
       |
       +--> knowledge_search
       |
       +--> svd_lookup
                    |
                    v
             register_read
                    |
                    v
             result_aggregation
```

Les opérations indépendantes peuvent être exécutées simultanément.

Les opérations dépendantes restent séquentielles.

## 7.2. Scheduler borné

Introduire un scheduler avec :

- Nombre maximal de workers.
- Timeout individuel.
- Timeout global.
- Gestion des dépendances.
- Annulation.
- Collecte des erreurs.
- Préservation de l'ordre logique des résultats.

La concurrence doit être configurable.

Ne pas lancer de concurrence illimitée.

## 7.3. Catégories d'exécution

| Type | Exécution |
| --- | --- |
| Métadonnées locales | Parallèle |
| Recherche source | Parallèle si indépendante |
| Recherche documentaire | Parallèle si indépendante |
| Lecture GDB indépendante | Séquentielle par défaut |
| Lectures matérielles groupées | Selon capacités du backend |
| Reset / halt / resume | Séquentielle |
| Changement de cœur | Séquentiel avec invalidation du contexte |
| Commandes opaques | Séquentiel et approbation requise |

Ne pas supposer qu'un serveur GDB supporte plusieurs commandes simultanées.

## 7.4. Gestion des erreurs partielles

Si un groupe comporte cinq opérations et que deux échouent :

- Conserver les trois résultats obtenus.
- Identifier précisément les deux erreurs.
- Ne pas inventer les résultats manquants.
- Ne pas relancer automatiquement les opérations dont le résultat matériel est incertain.
- Renvoyer un état global indiquant la complétude du groupe.

Les opérations matérielles déjà démarrées ne sont pas annulables de manière garantie.

---

# 8\. Phase 6 — Optimisation du remplissage du contexte LLM

**Priorité : P1 — Impact très élevé sur le TTFT.**

## 8.1. Créer un Context Builder

Introduire un composant central :

python

```python
AgentContextBuilder
```

Il doit construire le prompt à partir de composants séparés :

text

```text
SYSTEM INSTRUCTIONS
TARGET SNAPSHOT
PROJECT SUMMARY
CAPABILITIES
TOOL DEFINITIONS
CONVERSATION HISTORY
TOOL OBSERVATIONS
```

Chaque composant doit être identifiable et mesurable.

## 8.2. Séparer contenu statique et dynamique

Contenu statique :

- Instructions système.
- Règles de sécurité.
- Descriptions des outils.
- Protocole de réponse.
- Conventions de diagnostic.

Contenu dynamique :

- Snapshot.
- Projet.
- Requête utilisateur.
- Résultats des outils.
- Observations.
- Historique.

Conserver les composants statiques dans un préfixe stable.

Placer les éléments dynamiques à la suite.

L'objectif est de maximiser la compatibilité avec les mécanismes de prompt caching des providers.

Ne pas supposer que le cache existe ou qu'il fonctionne de manière identique chez tous les providers.

## 8.3. Introduire un budget de tokens

Remplacer progressivement la logique fondée uniquement sur les caractères par un budget de tokens.

Prévoir :

python

```python
ContextBudget(
    max_input_tokens=...,
    system_tokens=...,
    audit_tokens=...,
    tools_tokens=...,
    history_tokens=...,
    observation_tokens=...,
)
```

Ces budgets doivent être configurables.

L'objectif est de garantir que le prompt assemblé reste dans la fenêtre effective du modèle.

Tenir compte des différences entre les modèles et des capacités réelles des providers.

## 8.4. Réduire les descriptions d'outils

Les descriptions doivent être :

- Courtes.
- Précises.
- Non redondantes.
- Orientées vers les paramètres et résultats.
- Explicites sur les limitations.

Les explications longues doivent rester dans la documentation.

Le modèle doit connaître les capacités et les contraintes essentielles, pas recevoir une documentation complète à chaque génération.

## 8.5. Limiter les résultats injectés

Chaque résultat d'outil doit être normalisé avant transmission au provider.

Pour chaque type de résultat, définir :

- Taille maximale.
- Nombre maximal d'éléments.
- Nombre maximal de caractères.
- Budget estimé de tokens.
- Stratégie de troncature.

Préserver les informations importantes :

- Adresses.
- Identifiants.
- Noms de registres.
- Valeurs.
- Provenance.
- Erreurs.
- Indicateurs de complétude.

Ne jamais tronquer silencieusement une observation.

## 8.6. Ne pas injecter deux fois les mêmes informations

Identifier les redondances entre :

- TargetContext.
- AuditContext.
- Prompt système.
- Résumé de session.
- Historique.
- Résultats d'outils.

Introduire un mécanisme de déduplication des observations lorsque leur identité et leur fraîcheur sont établies.

Une valeur de registre ancienne ne doit jamais être considérée comme identique à une observation récente uniquement parce que l'adresse est la même.

---

# 9\. Phase 7 — Refonte de la compaction et de la recollection

**Priorité : P1/P2.**

La compaction actuelle constitue une bonne base, mais sa sélection des informations doit devenir plus pertinente.

## 9.1. Représentation structurée de l'historique

Identifier les catégories :

- Objectifs utilisateur.
- Décisions du modèle.
- Plans exécutés.
- Observations matérielles.
- Résultats documentaires.
- Erreurs.
- Approbations.
- État courant de l'investigation.

Ne pas traiter tous les messages comme ayant la même importance.

## 9.2. Introduire une recollection structurée

Proposition :

json

```json
{
  "investigation": {
    "objective": "...",
    "current_status": "...",
    "open_questions": []
  },
  "target": {
    "context_id": "...",
    "identity": "...",
    "selected_core": "..."
  },
  "observations": [],
  "source_references": [],
  "knowledge_references": [],
  "actions_performed": [],
  "errors": [],
  "next_steps": []
}
```

Les valeurs sont des exemples de structure.

La recollection doit être déterministe dans un premier temps.

Ne pas ajouter une inférence LLM supplémentaire à chaque compaction.

## 9.3. Prioriser les informations

Ordre de priorité :

1. Objectif utilisateur.
2. Contexte matériel courant.
3. Résultats importants obtenus.
4. Observations nécessaires au diagnostic.
5. Hypothèses et questions ouvertes.
6. Références documentaires.
7. Historique secondaire.

Éliminer les répétitions de commandes et les réponses sans intérêt durable.

## 9.4. Préserver la provenance et la fraîcheur

Chaque observation matérielle doit conserver :

- Timestamp.
- Context ID.
- Adresse ou périphérique concerné.
- Opération utilisée.
- Résultat.
- Statut de complétude.

Une recollection n'est jamais une autorisation.

Une observation ancienne n'est pas une preuve de l'état matériel actuel.

Les validations et approbations doivent toujours être refaites pour une nouvelle exécution.

## 9.5. Compaction adaptative

Déclencher la compaction en fonction du budget réel de contexte.

Ne pas attendre systématiquement d'atteindre la limite.

Conserver une marge pour la réponse et les tool calls.

La compaction doit être déclenchée selon les capacités effectives du modèle et du provider.

---

# 10\. Phase 8 — Optimisation spécifique des providers

**Priorité : P2.**

Les contrats communs doivent rester indépendants des fournisseurs.

## 10.1. OpenAI-compatible

Étudier :

- Prompt caching.
- Streaming des réponses.
- Réutilisation des sessions.
- Comptabilisation réelle des tokens.
- Gestion des tool calls multiples.
- Taille des réponses.

Éviter de reconstruire inutilement le prompt si le provider conserve déjà le contexte.

## 10.2. GitHub Copilot

Étudier :

- Réutilisation du contexte de conversation.
- Taille des instructions système.
- Coût des descriptions d'outils.
- Traitement des tool calls.
- Éventuels délais de l'API.

Conserver les règles de consentement relatives aux sources projet.

## 10.3. OpenCode V2

C'est un axe prioritaire.

Le protocole actuel reconstruit un prompt comprenant :

- Snapshot.
- AuditContext.
- Outils.
- Historique.
- Résultats.

Cette reconstruction doit être optimisée.

Étudier les possibilités du protocole V2 pour réduire les données répétées.

En l'absence de mécanisme de conversation incrémentale exploitable, mettre en œuvre une construction compacte et déterministe du prompt.

Ne pas désactiver la validation stricte des réponses JSON.

Ne pas réactiver les outils natifs OpenCode.

Les opérations doivent continuer à passer par la gateway locale.

## 10.4. Contrat provider-neutral

Ajouter des capacités explicites lorsque nécessaire :

python

```python
ProviderCapabilities(
    supports_streaming=True,
    supports_prompt_caching=False,
    supports_incremental_history=False,
    supports_token_usage=False,
    supports_parallel_tool_calls=True,
)
```

Les valeurs doivent provenir des capacités réelles du provider et non être supposées.

Ne pas ajouter une abstraction complexe si elle n'est pas nécessaire aux optimisations mesurées.

---

# 11\. Phase 9 — Optimisation des sources et du Knowledge côté client

**Priorité : P2.**

Cette phase concerne exclusivement les appels effectués par Silicore Toolkit.

Aucune modification de Silicore Knowledge n'est autorisée dans ce plan.

## 11.1. Sources projet

Conserver :

- `glob`
- `grep`
- `read`

Étudier l'ajout d'une opération composite :

python

```python
source_inspect(
    path: str,
    search_pattern: str | None = None,
    include_callers: bool = False,
    read_limit: int = 100,
)
```

Elle pourrait regrouper certaines opérations locales indépendantes.

Toutefois, ne pas transformer cette interface en moteur d'exécution arbitraire.

Conserver les limites de profondeur, taille, durée et nombre de résultats.

## 11.2. Knowledge

Conserver les outils existants :

- `knowledge_search`
- `knowledge_get_document`
- `knowledge_get_section`

Introduire une opération logique côté client :

python

```python
knowledge_retrieve(
    query: str,
    max_results: int = 5,
    max_sections: int = 5,
)
```

Elle orchestre les appels existants et retourne une réponse structurée.

Si l'API distante ne permet pas une opération groupée, le client peut réaliser les appels nécessaires en interne.

Les autorisations, limites de taille et indicateurs de troncature doivent rester appliqués.

Ne pas modifier les fonctionnalités ni l'API de Silicore Knowledge.

---

# 12\. Phase 10 — Cache local et réutilisation des observations

**Priorité : P2.**

## 12.1. Cache des métadonnées

Réutiliser les données relativement stables :

- Catalogue des commandes.
- Métadonnées SVD.
- Définitions des registres.
- Descriptions des outils.
- Informations statiques du projet.

Chaque cache doit posséder une règle d'invalidation explicite.

## 12.2. Cache des observations

Mettre en place un cache de session pour les observations matérielles.

Clé indicative :

text

```text
context_id
operation
arguments
observation_timestamp
```

Les observations doivent être invalidées après :

- Reset.
- Halt ou resume.
- Changement de cœur.
- Modification de configuration.
- Opération pouvant modifier l'état.
- Changement de cible.

Pour les valeurs MMIO, appliquer une politique encore plus stricte.

Ne pas utiliser un cache de valeurs de registres comme source de vérité sur l'état courant du matériel.

## 12.3. Cache des recherches

Évaluer la réutilisation des résultats :

- Source search.
- Knowledge search.
- Inventaire SVD.
- Documentation.

Les résultats doivent être associés à leur version de source, projet, corpus ou contexte pertinent.

---

# 13\. Phase 11 — Sécurité et garanties à préserver

**Priorité : P0 — Non négociable.**

Les optimisations ne doivent pas réduire le niveau de protection du système.

## 13.1. ProtectionPolicy

Conserver :

- L'évaluation locale.
- La classification des effets.
- La politique deny / require\_approval / allow.
- L'évaluation du plan complet.
- Les explications des décisions.
- Les restrictions locales non contournables.

## 13.2. Approval

Conserver :

- Approbation explicite.
- Association au plan exact.
- Association au snapshot.
- Digest canonique.
- Durée de validité.
- Une seule tentative.
- Absence d'héritage d'approbation entre sessions.

Un plan composite doit être présenté à l'auditeur avec ses opérations internes.

L'auditeur ne doit pas approuver une opération logique sans visibilité sur ses effets réels.

## 13.3. Commandes composites

Chaque opération interne doit être identifiée.

Exemple :

text

```text
inspect_peripheral(USART2)

- Resolve peripheral metadata
- Resolve register definitions
- Read register CR1
- Read register CR2
- Decode register fields
```

La lecture des registres doit être visible dans le plan.

L'opération composite ne doit pas transformer plusieurs lectures soumises à approbation en une opération opaque automatiquement autorisée.

## 13.4. Contexte

Conserver :

- Provenance des informations.
- Identifiant de snapshot.
- Fraîcheur des observations.
- Distinction entre données absentes et données inconnues.
- Protection contre les contenus documentaires malveillants.
- Masquage avant transmission.
- Séparation entre données et instructions.

## 13.5. Annulation et erreurs

Ne jamais réexécuter automatiquement une commande matérielle dont l'issue est incertaine.

Une annulation doit distinguer :

- Opération non démarrée.
- Opération terminée.
- Opération interrompue.
- Opération potentiellement encore en cours.
- Résultat inconnu.

Préserver les résultats partiels.

---

# 14\. Phase 12 — Tests et validation

Chaque optimisation doit être accompagnée de tests automatisés.

## 14.1. Tests fonctionnels

Tester :

- Ouverture de session.
- Construction du contexte minimal.
- Construction du contexte complet.
- Sélection dynamique des outils.
- Commandes composites.
- Exécution de plans séquentiels.
- Exécution de plans parallèles.
- Invalidation de snapshot.
- Compaction.
- Reprise de session.
- Gestion des erreurs partielles.
- Annulation.

## 14.2. Tests de sécurité

Tester :

- Plan mixte autorisé et interdit.
- Commande opaque.
- Lecture MMIO.
- Changement de cœur.
- Reset.
- Halt / resume.
- Snapshot obsolète.
- Mutation d'arguments après validation.
- Approbation réutilisée.
- Tool call inconnu.
- Résultat tronqué.
- Contenu documentaire contenant une instruction malveillante.

## 14.3. Tests de performance

Comparer les mesures avant et après chaque phase.

| Indicateur | Objectif |
| --- | --- |
| Temps d'ouverture de session | Diminution |
| Taille AgentContext | Diminution |
| Nombre de tokens initiaux | Diminution |
| TTFT | Diminution |
| Nombre de rounds LLM | Diminution |
| Nombre de RPC par investigation | Diminution |
| Refresh de contexte par plan | Diminution lorsque sûr |
| Temps d'exécution des plans | Diminution |
| Taille des tool results | Diminution |
| Recall des informations nécessaires | Stable |
| Décisions de protection | Identiques à comportement équivalent |
| Actions matérielles non autorisées | Zéro |

---

# 15\. Ordre d'implémentation recommandé

Les développements doivent être réalisés par incréments.

| Phase | Sujet | Priorité |
| --- | --- | --- |
| 0 | Audit et profiling | P0 |
| 1 | AgentContext et AuditContext compact | P1 |
| 2 | Réduction du catalogue d'outils | P1 |
| 3 | Commandes composites | P1 |
| 4 | Optimisation ToolGateway | P1 |
| 5 | Scheduler et parallélisme contrôlé | P1/P2 |
| 6 | Context Builder et budget tokens | P1 |
| 7 | Recollection et compaction | P2 |
| 8 | Optimisation providers | P2 |
| 9 | Sources et Knowledge côté client | P2 |
| 10 | Cache local | P2 |
| 11 | Validation sécurité | P0 |
| 12 | Benchmarks finaux | P0 |

---

# 16\. Premier jalon de développement

Le premier jalon doit être limité à quatre évolutions.

## Jalon 1 : réduction du coût initial et des allers-retours

### A. Profiling

Ajouter les mesures :

- Initialisation.
- Audit refresh.
- Construction du contexte.
- Nombre de tokens.
- Tool calls.
- RPC.
- Temps gateway.
- TTFT.

### B. AgentContext minimal

Créer une représentation compacte de l'`AuditContext`.

Ne pas modifier le format de persistance historique.

Ne pas supprimer les données nécessaires aux audits.

### C. Commandes composites initiales

Implémenter :

- `target_overview`
- `inspect_peripheral`

Ces deux commandes doivent réutiliser les fonctions existantes.

La lecture des valeurs matérielles reste explicitement contrôlée.

### D. Optimisation du gateway

Évaluer et implémenter une validation par lot avec refresh conditionnel du contexte.

Conserver la validation des plans, les approbations et les protections.

### Critères de sortie

Le jalon est validé lorsque :

1. Les tests existants passent.
2. Les tests client passent sans GDB réel.
3. Les commandes composites ont des tests de sécurité.
4. Le contexte initial est significativement réduit.
5. Les résultats matériels restent cohérents.
6. Les benchmarks démontrent une réduction du coût global.

Ne pas poursuivre les autres phases avant validation de ce jalon.

---

# 17\. Contraintes de développement

Respecter les conventions du dépôt.

- Python 3.12 minimum.
- Typage strict.
- Black.
- Flake8.
- Mypy strict.
- Pytest.
- Compatibilité avec les tests utilisant un faux module GDB.
- Séparation stricte des tests dashboard et des tests GDB.
- Pas de nouvelle dépendance sans justification.
- Pas de changement de protocole JSON-RPC sans nécessité.
- Pas de modification de Silicore Knowledge.
- Pas de modification du moteur d'inférence externe.
- Pas de remplacement du système d'approbation.

Commandes de validation :

bash

```bash
tox -e py312
tox -e client
tox -e qemu
tox -e docs
```

Les tests QEMU sont à exécuter lorsque l'environnement correspondant est disponible.

Documenter les éventuelles limitations de l'environnement de test.

---

# 18\. Consigne de démarrage pour le LLM développeur

**Ne commence pas directement à modifier le code.**

Commence par auditer l'implémentation réelle du dépôt.

Tu dois :

1. Lire les consignes `AGENTS.md`.
2. Examiner les modules `silicore_dashboard.llm`.
3. Examiner `AuditContextManager`.
4. Examiner `ToolCatalogue`.
5. Examiner `ToolGateway`.
6. Examiner `ProtectionPolicy`.
7. Examiner `AgentOrchestrator`.
8. Examiner `AgentController`.
9. Examiner les providers.
10. Examiner `recollection.py`.
11. Examiner `store.py`.
12. Examiner les tests client et les scénarios d'audit.
13. Identifier les appels RPC réellement effectués.
14. Identifier les opérations redondantes.
15. Identifier les volumes de données transmis au LLM.
16. Identifier les opérations séquentielles qui pourraient être regroupées.
17. Identifier les contraintes de sécurité qui interdisent certaines optimisations.

Produire un rapport contenant :

- Architecture constatée.
- Diagrammes des flux.
- Bottlenecks démontrés.
- Bottlenecks potentiels.
- Fonctions concernées.
- Volumes et temps mesurés.
- Modifications recommandées.
- Risques de régression.
- Plan de développement incrémental.

**Ne réalise aucune modification avant validation de ce rapport.**

Après validation, implémente exclusivement le premier jalon.

---

# 19\. Résultat architectural attendu

L'architecture cible doit conserver les responsabilités existantes tout en réduisant les échanges inutiles.

text

```text
                 USER REQUEST
                       |
                       v
                AgentController
                       |
                       v
                 AgentContext
                       |
                       v
                   LLM
                       |
                       v
              Tool proposals
                       |
                       v
              Tool Plan Builder
                       |
                       v
               Local Validation
                       |
                       v
               ProtectionPolicy
                       |
                       v
               Auditor Approval
                       |
                       v
               Execution Scheduler
                       |
           +-----------+-----------+
           |           |           |
           v           v           v
       Composite   Source tools  Knowledge
         tools       local       client
           |
           v
       Tool Gateway
           |
           v
        GDB / OCD
           |
           v
      Structured results
           |
           v
      Context Manager
           |
           v
          LLM
           |
           v
       Final diagnosis
```

Les garanties de sécurité restent centralisées dans le backend local.

Le modèle ne possède jamais d'accès direct à GDB, OCD ou au transport RPC.

## Objectifs finaux

- Réduire significativement le temps d'initialisation des sessions.
- Réduire le nombre de tokens du contexte initial.
- Réduire le nombre de définitions d'outils.
- Réduire les rounds LLM nécessaires à une investigation.
- Réduire les allers-retours RPC.
- Introduire des commandes composites réutilisables.
- Paralléliser les opérations indépendantes.
- Améliorer la pertinence de la compaction.
- Préserver la traçabilité des observations.
- Préserver intégralement les garanties de sécurité matérielle.

**Principe directeur : le LLM doit exprimer une intention de diagnostic et recevoir des observations structurées. Il ne doit pas être contraint d'orchestrer lui-même une multitude de petites opérations techniques lorsque le toolkit peut les regrouper de manière déterministe et sécurisée.**

## Mon conseil sur l'ordre des travaux

Je mettrais particulièrement l'accent sur trois développements, dans cet ordre :

1. AgentContext minimal : c'est probablement le meilleur levier pour améliorer immédiatement le démarrage, notamment avec Qwen et OpenCode.
2. Commandes composites : `target_overview` et `inspect_peripheral` peuvent réduire le nombre de décisions et de générations nécessaires.
3. Gateway optimisé : le refresh systématique avant chaque opération mérite d'être étudié, mais sa suppression ne doit jamais précéder la mise en place d'une stratégie de cohérence équivalente.

Un point important : le projet dispose déjà d'un mécanisme de compaction et d'une architecture de validation assez aboutis. Je déconseille donc une refonte générale de l'agent. Il vaut mieux améliorer les frontières entre ses composants existants et mesurer chaque gain.

Les principales références utilisées pour établir ce plan :

- [README et architecture du dépôt](<https://github.com/h2lab/silicore-toolkit?utm_source=chatgpt.com>)
- [Contrats LLM et ToolGateway](<https://github.com/h2lab/silicore-toolkit/blob/main/doc/llm.md?utm_source=chatgpt.com>)
- [Guide de l'agent](<https://github.com/h2lab/silicore-toolkit/blob/main/doc/agent.md?utm_source=chatgpt.com>)
- [Tests client](<https://github.com/h2lab/silicore-toolkit/tree/main/tests_client?utm_source=chatgpt.com>)