# Architecture technique et plan d'implémentation

# Intégration de pyGdbToolkit, OpenCode et d'un LLM Qwen local pour l'audit et le debug d'équipements embarqués

---

# 1\. Introduction

## 1.1 Contexte

Le projet pyGdbToolkit fournit un environnement logiciel permettant d'interagir avec des équipements électroniques embarqués à travers GDB, notamment pour l'inspection, le diagnostic et l'analyse de microcontrôleurs.

Le framework dispose également d'une architecture d'intégration LLM permettant de mettre à disposition d'un modèle de langage des fonctions d'observation et de diagnostic du matériel, tout en conservant des mécanismes de validation et de protection des opérations.

L'objectif de ce projet est d'étendre ces capacités en intégrant OpenCode comme environnement agentique et un modèle Qwen exécuté localement sur une infrastructure du réseau local.

L'association des trois technologies doit permettre de construire un assistant capable de :

- Comprendre une demande de diagnostic formulée en langage naturel.
- Analyser le code source du firmware.
- Identifier l'architecture du microcontrôleur.
- Interroger un équipement physique à travers GDB.
- Corréler les observations matérielles avec les informations logicielles.
- Réaliser des analyses de sécurité.
- Identifier des anomalies potentielles.
- Proposer des investigations complémentaires.
- Générer des rapports techniques argumentés.

L'ambition est de dépasser le simple chatbot connecté à GDB pour construire un véritable assistant d'audit et de diagnostic d'équipements embarqués.

## 1.2 Objectifs fonctionnels

Le système devra fournir deux grandes familles de fonctionnalités.

### A. Audit de sécurité

L'assistant devra pouvoir :

- Analyser le code C/C++ du firmware.
- Identifier les fonctions sensibles.
- Examiner les configurations mémoire.
- Analyser les interactions entre interruptions, DMA et périphériques.
- Identifier les risques associés aux interfaces de communication.
- Examiner les mécanismes de protection du microcontrôleur.
- Comparer les informations du code source avec les observations matérielles.
- Produire des constats de sécurité accompagnés de preuves.

### B. Diagnostic et debug

L'assistant devra pouvoir :

- Identifier automatiquement la cible matérielle.
- Interroger l'état de la session GDB.
- Analyser les registres CPU.
- Examiner les informations de fault.
- Identifier les périphériques disponibles.
- Examiner les configurations matérielles autorisées.
- Corréler les adresses d'exécution avec les symboles du firmware.
- Analyser les problèmes liés aux interruptions et au RTOS.
- Proposer des investigations complémentaires.

## 1.3 Principes directeurs

L'architecture devra respecter les principes suivants :

1. **Distribution des fonctions :** les ressources matérielles et logicielles sont hébergées sur trois équipements indépendants.
2. **Indépendance du fournisseur LLM :** pyGdbToolkit ne doit pas devenir dépendant d'un modèle particulier.
3. **Maîtrise de l'accès matériel :** aucune commande GDB libre ne doit être directement accessible au LLM.
4. **Séparation des responsabilités :** OpenCode orchestre les analyses, pyGdbToolkit maîtrise l'exécution matérielle.
5. **Confidentialité :** les échanges avec le modèle restent sur le réseau local.
6. **Traçabilité :** les observations, les décisions et les opérations doivent être journalisées.
7. **Évolutivité :** l'architecture doit permettre d'ajouter d'autres modèles, microcontrôleurs et clients.

---

# 2\. Architecture générale du système

## 2.1 Distribution sur trois équipements

L'architecture repose sur trois équipements physiques distincts, interconnectés par un réseau Ethernet local.

| Équipement | Fonction principale | Composants |
| --- | --- | --- |
| Équipement 1 | Serveur IA | Qwen, ollama.cpp, API OpenAI-compatible |
| Équipement 2 | Serveur de debug matériel | pyGdbServer, GDB, sonde ST-Link, carte STM32 |
| Équipement 3 | Poste opérateur et orchestration | pyGdbClient, backend LLM, MCP, OpenCode |

Cette séparation permet d'isoler les ressources de calcul du modèle, l'accès matériel et l'interface utilisateur.

### Équipement 1 : serveur IA

Il héberge le modèle Qwen local.

Ses responsabilités sont :

- Charger le modèle Qwen.
- Fournir une interface d'inférence.
- Traiter les requêtes de génération.
- Gérer les appels d'outils demandés par le modèle, lorsque le modèle et le serveur le permettent.
- Retourner les résultats au client.
- Ne jamais accéder directement au matériel.

Le serveur expose une API compatible avec l'API OpenAI, consommable par OpenCode.

### Équipement 2 : serveur de debug

Il héberge l'environnement d'accès au matériel.

Ses responsabilités sont :

- Héberger pyGdbServer.
- Gérer le processus GDB.
- Communiquer avec la sonde de debug.
- Accéder à la cible STM32 via SWD.
- Exposer les fonctions de pyGdbToolkit via son interface réseau.
- Maintenir le contexte de la cible et de la session de debug.

Ce serveur constitue la frontière entre le monde logiciel et l'équipement physique.

### Équipement 3 : poste opérateur

Il héberge l'environnement de travail de l'utilisateur et l'orchestration agentique.

Ses responsabilités sont :

- Héberger pyGdbClient.
- Héberger le backend LLM.
- Héberger l'adaptateur MCP.
- Exécuter OpenCode.
- Accéder au dépôt du firmware.
- Communiquer avec le serveur IA.
- Communiquer avec le serveur de debug.
- Présenter les résultats et les rapports à l'opérateur.

Ce poste constitue le point central de coordination des opérations.

## 2.2 Schéma général d'architecture

mermaid

```mermaid
flowchart TB

    USER["Utilisateur / Auditeur"]

    subgraph PC["ÉQUIPEMENT 3 — POSTE OPÉRATEUR"]
        OC["OpenCode"]
        AG["Agents spécialisés<br/>Audit / Debug"]
        MCP["Serveur MCP<br/>STM32 Audit"]
        CLIENT["pyGdbClient"]
        BACK["Backend LLM<br/>Adaptateur OpenCode"]
        FW["Firmware Workspace<br/>C / C++ / ELF / DWARF"]
        DB["Historique / Rapports"]
    end

    subgraph AI["ÉQUIPEMENT 1 — SERVEUR IA"]
        QWEN["Modèle Qwen local"]
        OLLAMA["ollama.cpp"]
        API["API compatible OpenAI"]
        OLLAMA --> QWEN
        API --> OLLAMA
    end

    subgraph DEBUG["ÉQUIPEMENT 2 — SERVEUR DEBUG"]
        SERVER["pyGdbServer"]
        GDB["GDB"]
        PROBE["ST-Link / SWD"]
        MCU["Carte STM32<br/>Cortex-M"]
        SERVER --> GDB
        GDB --> PROBE
        PROBE --> MCU
    end

    USER --> OC
    OC --> AG
    AG --> MCP
    MCP --> BACK
    BACK --> CLIENT
    CLIENT <-->|JSON-RPC / API pyGdbToolkit| SERVER
    OC <-->|API OpenAI-compatible| API
    OC --> FW
    MCP --> DB
    AG --> DB
```

Le schéma distingue deux flux indépendants :

- Le flux d'inférence entre OpenCode et le serveur Qwen.
- Le flux de diagnostic matériel entre le poste opérateur et pyGdbServer.

Le modèle n'est jamais directement connecté à pyGdbServer.

## 2.3 Principe de fonctionnement

Une demande utilisateur déclenche le cycle suivant :

1. L'utilisateur formule une demande dans OpenCode.
2. OpenCode transmet le contexte utile au modèle Qwen.
3. Le modèle élabore une stratégie d'analyse.
4. OpenCode décide de solliciter un outil MCP.
5. Le serveur MCP reçoit la demande.
6. Le backend pyGdbClient identifie le contexte matériel.
7. La demande est confrontée au catalogue d'outils et à la politique de protection.
8. Le ToolGateway valide l'opération.
9. Si nécessaire, une approbation humaine est demandée.
10. pyGdbServer exécute l'opération autorisée.
11. Le résultat revient au poste opérateur.
12. OpenCode transmet les observations au modèle.
13. Qwen interprète les résultats.
14. OpenCode présente le diagnostic et les recommandations.

Le modèle peut proposer des actions, mais ne décide jamais seul de leur autorisation.

---

# 3\. Description détaillée des composants

## 3.1 Équipement 1 : serveur IA Qwen

### 3.1.1 Rôle

Cet équipement est exclusivement dédié à l'inférence du modèle de langage.

Il doit fournir un service de génération accessible sur le réseau local.

L'utilisation d'un serveur compatible OpenAI permet de ne pas dépendre directement de l'implémentation interne d'Ollama ou d'un runtime particulier.

### 3.1.2 Composants logiciels

| Composant | Fonction |
| --- | --- |
| Linux | Système d'exploitation |
| ollama.cpp | Runtime d'inférence |
| Qwen | Modèle de langage |
| API OpenAI-compatible | Interface HTTP d'inférence |
| Monitoring | Suivi des ressources et des performances |

Le runtime et le modèle devront être choisis en fonction du matériel disponible.

Il conviendra notamment de vérifier la compatibilité entre :

- Le format des poids du modèle.
- Le runtime d'inférence retenu.
- La quantification utilisée.
- La taille du contexte.
- Les fonctionnalités de tool calling.
- Les sorties JSON structurées.

### 3.1.3 Interface réseau

Le serveur doit exposer une API HTTP compatible OpenAI.

Exemple de configuration logique :

text

```text
http://AI_SERVER_IP:AI_API_PORT/v1
```

Les opérations attendues sont notamment :

text

```text
GET  /v1/models

POST /v1/chat/completions
```

Le chemin exact, les méthodes disponibles et les éventuelles extensions devront être vérifiés avec la version d'ollama.cpp retenue.

OpenCode devra utiliser cette API comme fournisseur de modèle.

### 3.1.4 Configuration du modèle

Le premier modèle de référence sera un modèle Qwen Instruct disposant de capacités adaptées à l'analyse de code et à l'utilisation d'outils.

La sélection finale devra être réalisée par benchmark.

Critères :

- Compréhension du C/C++ embarqué.
- Analyse des structures de données.
- Compréhension des architectures ARM Cortex-M.
- Respect des schémas JSON.
- Fiabilité des appels de fonctions.
- Capacité à interpréter les résultats GDB.
- Qualité du raisonnement sur des observations matérielles.
- Consommation mémoire et latence.

Il est recommandé de commencer avec un modèle de taille intermédiaire, puis de comparer les résultats avec un modèle plus important si les ressources matérielles le permettent.

### 3.1.5 Sécurité

Le serveur IA doit :

- Être accessible uniquement depuis les équipements autorisés.
- Ne pas exposer directement son API à Internet.
- Ne pas disposer d'accès au serveur de debug.
- Ne pas héberger de scripts de contrôle matériel.
- Journaliser les requêtes selon la politique de confidentialité retenue.

Le trafic réseau entre le poste opérateur et le serveur IA devra être protégé, notamment par TLS si l'environnement le permet.

---

## 3.2 Équipement 2 : serveur de debug pyGdbServer

### 3.2.1 Rôle

Ce serveur constitue l'interface d'accès à la cible matérielle.

Il héberge pyGdbServer et les composants nécessaires au pilotage de GDB.

Il est physiquement connecté à la carte électronique.

### 3.2.2 Architecture matérielle

Exemple de configuration :

text

```text
Serveur Linux
    |
    +-- pyGdbServer
    |
    +-- GDB
    |
    +-- ST-Link
            |
            +-- SWD
                    |
                    +-- STM32 Cortex-M
```

La sonde peut être intégrée à une carte Nucleo ou externe.

Le serveur doit disposer des droits d'accès aux interfaces USB nécessaires.

### 3.2.3 Composants logiciels

| Composant | Fonction |
| --- | --- |
| Linux | Système d'exploitation |
| pyGdbServer | Service de debug |
| GDB | Moteur de debug |
| ST-Link tools | Gestion de la sonde |
| pyGdbToolkit | Commandes et fonctions d'analyse |
| SVD | Description des périphériques |
| Firmware ELF | Symboles et informations de debug |

### 3.2.4 Responsabilités de pyGdbServer

Le serveur doit assurer :

- L'initialisation de la cible.
- L'établissement de la session GDB.
- La gestion du contexte matériel.
- L'exécution des commandes autorisées.
- La récupération des observations.
- La transmission des résultats au client.
- La gestion des erreurs de communication.
- La cohérence de l'état de la session.

### 3.2.5 Interface réseau

Le serveur doit exposer l'interface RPC prévue par pyGdbToolkit.

Le transport exact, le port et les méthodes disponibles doivent être repris de la version installée du projet.

Le poste opérateur doit pouvoir :

- Ouvrir une session.
- Identifier la cible.
- Obtenir son état.
- Interroger le catalogue d'outils.
- Soumettre des demandes d'analyse.
- Recevoir les résultats.

Le serveur ne doit pas exposer un accès GDB général au réseau local.

### 3.2.6 Isolation et sécurité

Le serveur de debug doit être considéré comme un équipement sensible.

Mesures recommandées :

- Firewall local.
- Autorisation des connexions depuis le seul poste opérateur.
- Authentification si le transport le permet.
- Réseau dédié ou VLAN.
- Un seul propriétaire de la session GDB.
- Journalisation des opérations.
- Protection contre les accès concurrents.
- Interdiction des commandes GDB arbitraires depuis les interfaces LLM.

---

## 3.3 Équipement 3 : poste opérateur et orchestration

### 3.3.1 Rôle

Cet équipement est le centre de commande du système.

Il héberge l'ensemble des composants nécessaires à l'interaction avec l'utilisateur et à la coordination des opérations.

### 3.3.2 Composants

| Composant | Fonction |
| --- | --- |
| OpenCode | Interface agentique |
| Qwen Provider | Connexion au modèle local |
| pyGdbClient | Client pyGdbToolkit |
| Backend LLM | Adaptation entre OpenCode et pyGdbToolkit |
| MCP Server | Exposition des outils |
| Firmware Workspace | Accès au code source |
| ContextStore | Conservation du contexte |
| SQLite | Historique et métadonnées |
| Reporting | Production des rapports |

### 3.3.3 Organisation logicielle

text

```text
operator-pc/
│
├── opencode/
│   ├── opencode.json
│   ├── agents/
│   │   ├── stm32-auditor.md
│   │   └── stm32-debugger.md
│   └── instructions/
│
├── pygdbclient/
│   └── pyGdbClient
│
├── stm32-audit-mcp/
│   └── src/
│       └── stm32_audit_mcp/
│
├── firmware-workspace/
│   ├── src/
│   ├── include/
│   ├── linker/
│   ├── build/
│   └── documentation/
│
├── reports/
│   ├── audit/
│   └── debug/
│
├── database/
│
└── config/
```

### 3.3.4 pyGdbClient

pyGdbClient assure la communication avec pyGdbServer.

Il constitue le point d'entrée vers les fonctionnalités de pyGdbToolkit.

Il doit notamment permettre :

- La récupération du contexte de la cible.
- La consultation de l'état de debug.
- L'accès au catalogue des outils.
- La soumission des demandes d'exécution.
- La réception des observations.
- L'application des règles de validation prévues par le framework.

Le client doit conserver la logique de protection existante.

### 3.3.5 Backend LLM

Le backend LLM est un composant essentiel.

Il permet de connecter l'architecture existante de pyGdbToolkit à l'environnement agentique OpenCode.

Deux approches sont envisageables :

**Approche recommandée : adaptateur MCP externe.**

OpenCode utilise le modèle Qwen et appelle les outils du serveur MCP.

Le serveur MCP utilise pyGdbClient pour interroger pyGdbServer.

Cette approche évite de rendre pyGdbToolkit dépendant d'OpenCode.

**Approche complémentaire : adaptateur LLM interne.**

Un backend supplémentaire peut être développé dans la couche `pyGdbClient.llm` afin de fournir une interface unifiée vers différents environnements agentiques.

Il pourra être étudié dans une deuxième phase.

Pour le POC, l'adaptateur MCP externe est privilégié.

---

# 4\. Interfaces d'échange entre les équipements

## 4.1 Synthèse des communications

| Source | Destination | Interface | Fonction |
| --- | --- | --- | --- |
| OpenCode | Serveur Qwen | HTTP / OpenAI-compatible | Inférence |
| OpenCode | Serveur MCP local | MCP / STDIO | Appels d'outils |
| Serveur MCP | pyGdbClient | API Python | Accès au framework |
| pyGdbClient | pyGdbServer | RPC pyGdbToolkit | Commandes de diagnostic |
| pyGdbServer | GDB | Interface locale | Pilotage debug |
| GDB | ST-Link | USB / interface locale | Communication sonde |
| ST-Link | STM32 | SWD | Accès à la cible |

## 4.2 Interface OpenCode / Qwen

Cette interface utilise une API compatible OpenAI.

Le serveur Qwen doit fournir les opérations nécessaires à la génération conversationnelle et à la gestion des appels d'outils.

Exemple logique :

text

```text
OpenCode
    |
    | HTTP POST
    |
    +-- /v1/chat/completions
              |
              v
        ollama.cpp
              |
              v
          Qwen
```

Le modèle ne communique jamais directement avec le serveur MCP.

C'est OpenCode qui reçoit les propositions de tool calling et décide de les exécuter.

Il faut vérifier que la version d'OpenCode et le runtime Qwen sont compatibles avec le format d'appel d'outils utilisé.

## 4.3 Interface OpenCode / MCP

Le serveur MCP est hébergé sur le poste opérateur.

Il est lancé comme processus local par OpenCode.

Le transport recommandé est STDIO.

Avantages :

- Pas de port réseau supplémentaire.
- Déploiement simple.
- Isolation du service MCP.
- Pas de dépendance à un serveur MCP distant.
- Facilité de débogage.

Le serveur expose des outils métier.

Exemple :

text

```text
stm32_get_target
stm32_get_status
stm32_get_peripherals
stm32_get_fault_info
stm32_run_diagnostic
stm32_run_secscan
```

Ces outils sont déclarés dans le protocole MCP.

## 4.4 Interface MCP / pyGdbClient

Le serveur MCP doit utiliser directement les interfaces Python du client pyGdbToolkit.

Le principe est de construire une couche d'adaptation.

mermaid

```mermaid
flowchart LR

    MCP["MCP Tool"]
    ADAPTER["PyGdbAuditBackend"]
    CLIENT["pyGdbClient"]
    GATEWAY["ToolGateway"]
    SERVER["pyGdbServer"]

    MCP --> ADAPTER
    ADAPTER --> CLIENT
    CLIENT --> GATEWAY
    GATEWAY --> SERVER
```

Les noms et signatures exacts des classes doivent être vérifiés dans la version du dépôt utilisée.

Il ne faut pas créer une seconde implémentation de la logique de sécurité dans l'adaptateur MCP.

## 4.5 Interface pyGdbClient / pyGdbServer

Cette interface utilise le protocole RPC de pyGdbToolkit.

Elle permet de transmettre les demandes d'analyse au serveur de debug.

Les échanges doivent comprendre :

- Un identifiant de requête.
- Le nom de l'opération.
- Les paramètres.
- Le contexte de session.
- Le résultat.
- Les informations d'erreur.

Les détails du protocole doivent être documentés à partir du code source de pyGdbToolkit.

Il est recommandé de créer un document de correspondance entre chaque outil MCP et son opération pyGdbToolkit réelle.

## 4.6 Interface pyGdbServer / GDB

Cette communication reste locale au serveur matériel.

GDB assure les fonctions de debug.

Il ne doit pas être exposé directement à OpenCode.

Les opérations passent par les interfaces contrôlées de pyGdbToolkit.

---

# 5\. Architecture du serveur MCP

## 5.1 Objectifs

Le serveur MCP est l'adaptateur entre OpenCode et pyGdbToolkit.

Il doit :

- Déclarer les outils accessibles.
- Décrire leurs paramètres.
- Vérifier les arguments.
- Appliquer des restrictions locales complémentaires.
- Transmettre les demandes au backend pyGdbClient.
- Récupérer les résultats.
- Normaliser les réponses.
- Assurer la traçabilité.

## 5.2 Organisation du dépôt

text

```text
stm32-audit-mcp/
│
├── pyproject.toml
├── README.md
│
├── src/
│   └── stm32_audit_mcp/
│       ├── __init__.py
│       ├── server.py
│       ├── config.py
│       ├── session.py
│       ├── backend.py
│       │
│       ├── tools/
│       │   ├── target.py
│       │   ├── status.py
│       │   ├── memory.py
│       │   ├── peripherals.py
│       │   ├── registers.py
│       │   ├── faults.py
│       │   ├── diagnostics.py
│       │   └── security.py
│       │
│       ├── policy/
│       │   ├── access_control.py
│       │   └── approval.py
│       │
│       ├── models/
│       │   ├── target.py
│       │   ├── observation.py
│       │   └── finding.py
│       │
│       └── reporting/
│           ├── evidence.py
│           └── report.py
│
└── tests/
    ├── test_tools.py
    ├── test_backend.py
    ├── test_policy.py
    └── test_integration.py
```

## 5.3 Catalogue des outils MCP

Le POC doit commencer avec un catalogue réduit.

| Outil | Fonction | Niveau |
| --- | --- | --- |
| `stm32_get_target` | Identification du MCU | Lecture |
| `stm32_get_status` | État de la session | Lecture |
| `stm32_get_memory_map` | Cartographie mémoire | Lecture contrôlée |
| `stm32_get_peripherals` | Informations SVD | Lecture |
| `stm32_get_registers` | Registres CPU | Lecture contrôlée |
| `stm32_get_fault_info` | Diagnostic fault | Lecture contrôlée |
| `stm32_run_diagnostic` | Procédure prédéfinie | Selon procédure |
| `stm32_run_secscan` | Audit de sécurité | Selon procédure |
| `stm32_request_action` | Demande d'opération | Approbation |

Les outils génériques de commande GDB, MI ou OCD ne doivent pas être exposés au modèle.

## 5.4 Exemple de squelette Python

python

```python
from mcp.server.fastmcp import FastMCP

from stm32_audit_mcp.backend import PyGdbAuditBackend

mcp = FastMCP("stm32-audit")

backend = PyGdbAuditBackend.from_config(
    "config.yaml"
)


@mcp.tool()
async def stm32_get_target() -> dict:
    """Return validated STM32 target information."""
    return await backend.get_target_context()


@mcp.tool()
async def stm32_get_status() -> dict:
    """Return debug session status."""
    return await backend.get_target_status()


@mcp.tool()
async def stm32_get_peripherals() -> dict:
    """Return peripheral metadata."""
    return await backend.get_peripherals()


@mcp.tool()
async def stm32_get_fault_info() -> dict:
    """Return available Cortex-M fault observations."""
    return await backend.get_fault_info()


@mcp.tool()
async def stm32_run_diagnostic(
    diagnostic_id: str
) -> dict:
    """Run a predefined and validated diagnostic."""
    return await backend.run_diagnostic(
        diagnostic_id
    )


if __name__ == "__main__":
    mcp.run(transport="stdio")
```

Ce code constitue un squelette et nécessite le développement de `PyGdbAuditBackend`.

Les méthodes du backend devront être reliées aux API réelles de pyGdbClient et aux opérations du ToolGateway.

---

# 6\. Intégration OpenCode

## 6.1 Rôle d'OpenCode

OpenCode constitue l'environnement agentique principal.

Il est responsable :

- De l'interaction utilisateur.
- De la planification des analyses.
- De la gestion des agents spécialisés.
- De la sélection des outils MCP.
- De la transmission des requêtes au modèle Qwen.
- De la synthèse des résultats.
- De la génération des rapports.

Il ne doit pas gérer directement le transport GDB.

## 6.2 Configuration du fournisseur Qwen

Le fournisseur de modèle doit être configuré pour utiliser le serveur compatible OpenAI.

Exemple de principe :

text

```text
Provider: OpenAI-compatible

Base URL:
http://AI_SERVER_IP:AI_API_PORT/v1

Model:
QWEN_MODEL_NAME
```

La configuration exacte devra suivre le mécanisme de fournisseur personnalisé de la version d'OpenCode installée.

Il faudra vérifier :

- La découverte du modèle.
- La compatibilité des requêtes chat.
- Le fonctionnement des appels d'outils.
- Les limites de contexte.
- La gestion des erreurs HTTP.
- Les éventuelles particularités du format des réponses.

## 6.3 Configuration MCP

Exemple de configuration OpenCode :

json

```json
{
  "$schema": "https://opencode.ai/config.json",

  "mcp": {
    "stm32-audit": {
      "type": "local",
      "command": [
        "/opt/stm32-audit/.venv/bin/python",
        "-m",
        "stm32_audit_mcp.server"
      ],
      "enabled": true
    }
  }
}
```

Cette configuration permet à OpenCode de démarrer le serveur MCP local.

Le fournisseur Qwen sera configuré séparément.

## 6.4 Agents spécialisés

Deux agents spécialisés seront créés.

### Agent STM32 Auditor

Mission :

- Analyse statique du firmware.
- Analyse des fonctions sensibles.
- Identification des anomalies potentielles.
- Analyse des configurations mémoire.
- Analyse des périphériques.
- Corrélation des informations matérielles et logicielles.
- Production de rapports d'audit.

### Agent STM32 Debugger

Mission :

- Diagnostic HardFault.
- Analyse des registres CPU.
- Interprétation des stack frames.
- Analyse des exceptions.
- Analyse DMA et interruptions.
- Analyse des problèmes RTOS.
- Corrélation avec les symboles ELF.

### Agent coordinateur

L'agent principal OpenCode est chargé de :

- Comprendre la demande utilisateur.
- Déterminer le type d'analyse.
- Solliciter les agents spécialisés.
- Coordonner les résultats.
- Éviter les investigations redondantes.
- Produire une synthèse globale.

Les agents utilisent le même serveur MCP.

Un seul mécanisme doit être propriétaire de la session matérielle.

---

# 7\. Backend LLM de pyGdbToolkit

## 7.1 Objectif

Le support LLM existant de pyGdbToolkit doit rester indépendant du runtime IA.

L'intégration OpenCode doit donc être conçue comme une extension et non comme un remplacement.

Le backend LLM doit permettre de conserver une architecture ouverte.

Les fournisseurs futurs pourront être :

- GitHub Copilot.
- API OpenAI.
- API compatible OpenAI.
- Qwen local.
- Autres modèles locaux.

## 7.2 Architecture proposée

mermaid

```mermaid
flowchart TB

    USER["Utilisateur"]

    subgraph AGENT["Couche agentique"]
        OC["OpenCode"]
        QWEN["Qwen local"]
    end

    subgraph PYCLIENT["pyGdbClient"]
        MCP["Adaptateur MCP"]
        LLM["Contrats LLM existants"]
        GATEWAY["ToolGateway"]
        POLICY["ProtectionPolicy"]
    end

    SERVER["pyGdbServer"]

    USER --> OC
    OC <--> QWEN
    OC <--> MCP
    MCP --> GATEWAY
    GATEWAY --> POLICY
    GATEWAY --> SERVER
```

## 7.3 Stratégie de développement

Pour la première version :

- Le backend MCP sera développé en dehors du dépôt pyGdbToolkit.
- Il réutilisera pyGdbClient.
- Il utilisera les protections existantes.
- Il ne modifiera pas les contrats LLM internes.

Dans une deuxième version, un adaptateur dédié pourra être intégré au package pyGdbClient.llm.

Cette approche minimise les modifications du projet existant.

---

# 8\. Gestion du contexte et des données

## 8.1 Contexte matériel

Chaque demande doit être associée à un contexte matériel.

Ce contexte doit notamment contenir :

- Identifiant de session.
- Famille du microcontrôleur.
- Référence du composant.
- Architecture du cœur.
- État de la cible.
- Interface de debug.
- Firmware chargé.
- Version du firmware.
- Informations de compilation.
- Informations SVD disponibles.

## 8.2 Contexte logiciel

Le poste opérateur doit mettre à disposition :

- Les sources C/C++.
- Les fichiers d'en-tête.
- Les fichiers linker.
- Les fichiers ELF.
- Les fichiers map.
- Les fichiers SVD.
- Les configurations de compilation.
- La documentation technique.

Les fichiers ELF et DWARF sont particulièrement importants pour faire le lien entre les observations GDB et le code source.

## 8.3 Gestion des versions

Chaque rapport doit référencer :

- Le hash du firmware.
- La version du dépôt source.
- La cible matérielle.
- La version pyGdbToolkit.
- La version du modèle Qwen.
- La configuration du diagnostic.
- La date de l'analyse.

Cette traçabilité permet de reproduire une investigation.

## 8.4 Format des constats

Les résultats d'audit doivent être structurés.

Exemple :

json

```json
{
  "finding_id": "STM32-DMA-001",
  "category": "configuration",
  "severity": "medium",
  "title": "DMA buffer configuration inconsistency",

  "target": {
    "family": "STM32",
    "architecture": "Cortex-M"
  },

  "firmware": {
    "version": "1.0",
    "commit": "firmware-commit"
  },

  "evidence": [
    {
      "source": "firmware",
      "reference": "dma.c",
      "observation": "Configured buffer size"
    },
    {
      "source": "pyGdbToolkit",
      "reference": "hardware observation",
      "observation": "Observed configuration"
    }
  ],

  "hypothesis": "Potential DMA buffer boundary mismatch",

  "confidence": "medium",

  "recommendations": [
    "Review buffer boundaries",
    "Verify memory region configuration"
  ],

  "validation_status": "pending"
}
```

Le modèle ne doit pas fabriquer des valeurs d'observation.

Les constats doivent distinguer les preuves réelles, les hypothèses et les recommandations.

---

# 9\. Sécurité générale de l'architecture

## 9.1 Principe de séparation des responsabilités

Le LLM n'est pas une autorité d'exécution.

OpenCode ne doit pas être considéré comme une barrière de sécurité suffisante.

La protection des opérations matérielles doit rester dans pyGdbToolkit.

## 9.2 Trois niveaux de contrôle

### Niveau 1 : OpenCode

- Permissions restrictives.
- Bash interdit pour les agents d'audit.
- Écriture de fichiers contrôlée.
- Accès MCP limité.
- Pas d'accès libre au système de debug.

### Niveau 2 : serveur MCP

- Validation des arguments.
- Catalogue d'outils limité.
- Contrôle des types.
- Contrôle des plages mémoire.
- Gestion des sessions.
- Limitation des appels.
- Journalisation.

### Niveau 3 : pyGdbToolkit

- ToolCatalogue.
- ToolGateway.
- ProtectionPolicy.
- Auditor Approval.
- Validation du contexte.
- Contrôle des opérations.
- Journalisation des résultats.

## 9.3 Classification des opérations

| Catégorie | Exemples | Politique |
| --- | --- | --- |
| Observation logicielle | Informations du firmware | Autorisée |
| Observation matérielle | État CPU documenté | Autorisée selon outil |
| Lecture MMIO | Registre périphérique | Refus par défaut, sauf qualification |
| Modification mémoire | Écriture RAM | Interdite dans le POC initial |
| Modification registre | Écriture périphérique | Interdite |
| Modification Flash | Programmation | Interdite |
| Commande GDB libre | Console arbitraire | Interdite |

## 9.4 Gestion des opérations incertaines

Une interruption de communication ne signifie pas qu'une opération n'a pas été exécutée.

Le système doit donc :

- Enregistrer l'identifiant de l'opération.
- Distinguer les états terminé, refusé, en cours et inconnu.
- Ne pas rejouer automatiquement une opération matérielle incertaine.
- Revalider le contexte avant une nouvelle demande.

## 9.5 Sécurité réseau

Les communications doivent être limitées aux flux nécessaires.

| Flux | Protection recommandée |
| --- | --- |
| Poste opérateur → Serveur IA | HTTPS ou réseau isolé |
| Poste opérateur → Serveur debug | RPC authentifié si disponible |
| Serveur debug → STM32 | Interface physique dédiée |
| Serveur IA → Serveur debug | Aucun accès |

L'API OpenAI-compatible ne doit pas être exposée à Internet.

Les adresses réseau et ports seront définis dans la configuration du déploiement.

---

# 10\. Scénarios fonctionnels de validation

## 10.1 Scénario 1 : identification et inventaire matériel

Demande utilisateur :

« Identifie le microcontrôleur connecté et donne-moi les informations disponibles sur son architecture et ses périphériques. »

Workflow :

1. OpenCode transmet la demande à Qwen.
2. Qwen propose un appel `stm32_get_target`.
3. OpenCode appelle le serveur MCP.
4. Le serveur MCP interroge pyGdbClient.
5. pyGdbToolkit récupère le contexte matériel.
6. Les résultats sont transmis au modèle.
7. Le modèle synthétise les informations.

Résultat attendu :

- Identification du MCU.
- Architecture CPU.
- État de la session.
- Périphériques disponibles.
- Informations manquantes.

## 10.2 Scénario 2 : analyse HardFault

Demande utilisateur :

« Analyse le HardFault présent sur la cible et identifie les causes possibles. »

Le workflow doit récupérer les observations disponibles :

- CFSR.
- HFSR.
- MMFAR.
- BFAR.
- SHCSR.
- MSP.
- PSP.
- EXC\_RETURN.
- Stack frame.

Les valeurs doivent être accompagnées de leurs indicateurs de validité et de leur provenance.

Le modèle doit ensuite rapprocher les informations de la table des symboles et du code source.

Résultat attendu :

- Description de l'exception.
- Adresse d'exécution.
- Fonction concernée si identifiable.
- Hypothèses de causes.
- Éléments confirmés.
- Éléments restant à vérifier.

## 10.3 Scénario 3 : audit DMA

Demande utilisateur :

« Réalise un audit du sous-système DMA et identifie les incohérences potentielles entre le firmware et la cible. »

Workflow :

1. Analyse des sources.
2. Identification des canaux et périphériques.
3. Analyse des buffers.
4. Vérification des sections mémoire.
5. Consultation des informations SVD.
6. Récupération des observations autorisées.
7. Comparaison.
8. Génération des constats.

Résultat attendu :

- Liste des configurations analysées.
- Anomalies potentielles.
- Références aux sources.
- Références aux observations matérielles.
- Niveau de confiance.
- Recommandations.

## 10.4 Scénario 4 : audit de sécurité global

Demande utilisateur :

« Réalise un audit de sécurité du firmware STM32 et identifie les principaux risques. »

L'analyse devra couvrir :

- Gestion mémoire.
- Interfaces de communication.
- Interruptions.
- DMA.
- Gestion des exceptions.
- Protection du firmware.
- Interfaces de debug.
- Configuration du démarrage.
- Gestion des données sensibles.

Le rapport final doit séparer :

- Les vulnérabilités confirmées.
- Les anomalies de configuration.
- Les risques potentiels.
- Les recommandations.
- Les éléments non vérifiables.

---

# 11\. Plan d'implémentation

Le développement est organisé en six phases.

## Phase 1 : infrastructure et validation des trois équipements

Objectifs :

- Installer et configurer les trois environnements.
- Vérifier la connectivité réseau.
- Installer pyGdbToolkit.
- Vérifier le fonctionnement de GDB.
- Vérifier l'accès à la cible STM32.
- Installer ollama.cpp.
- Charger un modèle Qwen.
- Vérifier l'API OpenAI-compatible.
- Installer OpenCode.

Livrables :

- Trois équipements opérationnels.
- Documentation de déploiement.
- Configuration réseau.
- Validation de l'inférence locale.
- Validation de la session GDB.

## Phase 2 : développement du backend MCP

Objectifs :

- Créer le projet `stm32-audit-mcp`.
- Développer `PyGdbAuditBackend`.
- Connecter pyGdbClient.
- Identifier les opérations existantes.
- Mapper les outils MCP.
- Ajouter la validation des arguments.
- Intégrer les contrôles pyGdbToolkit.
- Implémenter la journalisation.

Livrables :

- Serveur MCP opérationnel.
- Catalogue initial des outils.
- Tests unitaires.
- Tests de sécurité.

## Phase 3 : intégration OpenCode / Qwen

Objectifs :

- Configurer le fournisseur Qwen.
- Configurer la connexion MCP.
- Créer les agents spécialisés.
- Définir les prompts.
- Vérifier les appels d'outils.
- Vérifier la gestion des erreurs.
- Mesurer les temps de réponse.

Livrables :

- Assistant conversationnel fonctionnel.
- Agent Audit.
- Agent Debug.
- Configuration reproductible.

## Phase 4 : développement des scénarios de diagnostic

Objectifs :

- Identifier la cible.
- Analyser les registres CPU.
- Analyser les faults.
- Corréler les observations avec les symboles ELF.
- Analyser les périphériques.
- Développer les procédures DMA et UART.

Livrables :

- Diagnostic HardFault.
- Audit DMA.
- Analyse UART.
- Rapports structurés.

## Phase 5 : développement de l'audit de sécurité

Objectifs :

- Analyser le code source.
- Identifier les fonctions sensibles.
- Examiner les configurations matérielles.
- Corréler les observations.
- Définir les niveaux de gravité.
- Générer les rapports d'audit.

Livrables :

- Agent d'audit fonctionnel.
- Format de constat normalisé.
- Rapport de sécurité.

## Phase 6 : validation globale

Objectifs :

- Tester les différents scénarios.
- Tester les refus d'opérations.
- Vérifier la confidentialité.
- Vérifier la traçabilité.
- Évaluer la précision des diagnostics.
- Évaluer la qualité des rapports.
- Documenter les limites.

Livrables :

- Rapport de validation.
- Rapport de sécurité.
- Démonstrateur POC.
- Documentation technique.

---

# 12\. Planning prévisionnel

| Semaine | Travaux | Résultat |
| --- | --- | --- |
| 1 | Installation et configuration des équipements | Infrastructure opérationnelle |
| 2 | Backend Python et serveur MCP | Communication MCP / pyGdbClient |
| 3 | Intégration OpenCode / Qwen | Agent opérationnel |
| 4 | Diagnostic matériel | Analyse HardFault et périphériques |
| 5 | Audit firmware | Premiers rapports de sécurité |
| 6 | Validation globale | POC documenté |

Ce planning suppose que les interfaces existantes de pyGdbToolkit sont suffisamment stables et documentées.

Des travaux supplémentaires seront nécessaires si le transport réseau, la gestion des sessions ou les fonctionnalités d'observation requises ne sont pas disponibles dans la version retenue.

---

# 13\. Critères d'acceptation du POC

Le POC sera considéré comme fonctionnel lorsque les critères suivants seront satisfaits.

| ID | Critère | Résultat attendu |
| --- | --- | --- |
| POC-01 | Inférence Qwen locale | Communication fonctionnelle |
| POC-02 | OpenCode / MCP | Outils visibles et utilisables |
| POC-03 | MCP / pyGdbClient | Communication fonctionnelle |
| POC-04 | pyGdbClient / pyGdbServer | Session opérationnelle |
| POC-05 | Identification STM32 | Identification cohérente |
| POC-06 | Analyse périphériques | Informations disponibles |
| POC-07 | Analyse HardFault | Rapport cohérent |
| POC-08 | Audit DMA | Incohérences de test détectées |
| POC-09 | Audit sécurité | Constats documentés |
| POC-10 | Opération interdite | Refus systématique |
| POC-11 | Timeout | Pas de retry matériel aveugle |
| POC-12 | Traçabilité | Historique exploitable |
| POC-13 | Confidentialité | Aucun transfert du firmware vers un service externe |

---

# 14\. Évolutions possibles après le POC

L'architecture devra permettre d'ajouter progressivement de nouvelles capacités.

## 14.1 Extension à d'autres familles de microcontrôleurs

- NXP.
- ESP32.
- Renesas.
- Microcontrôleurs ARM Cortex-M supplémentaires.
- Autres architectures supportées par GDB et pyGdbToolkit.

## 14.2 Extension RTOS

- FreeRTOS.
- Zephyr.
- Autres environnements supportés.

## 14.3 Multi-agents avancés

Possibilité d'ajouter :

- Agent Firmware Analyst.
- Agent Hardware Analyst.
- Agent Fault Analyst.
- Agent Security Auditor.
- Agent RTOS Analyst.
- Agent Report Generator.

## 14.4 Historisation des audits

La base de données pourra permettre :

- Comparaison de plusieurs versions du firmware.
- Comparaison de plusieurs sessions de debug.
- Historisation des anomalies.
- Suivi des corrections.
- Reproductibilité des diagnostics.

## 14.5 Interface utilisateur complémentaire

Un dashboard dédié pourra être ajouté pour présenter :

- État de la cible.
- État de la session GDB.
- Historique des audits.
- Liste des anomalies.
- État des validations humaines.
- Rapports de diagnostic.

OpenCode pourra rester l'interface conversationnelle principale.

---

# 15\. Risques techniques et points de vigilance

| Risque | Conséquence | Mesure proposée |
| --- | --- | --- |
| Tool calling Qwen insuffisant | Appels MCP incorrects | Benchmark préalable |
| Incompatibilité OpenCode / API locale | Échec d'inférence | Test d'intégration |
| Interfaces pyGdbToolkit non adaptées | Développement supplémentaire | Étude des RPC existants |
| Concurrence GDB | Session incohérente | Propriétaire unique de la session |
| Lecture MMIO dangereuse | Modification involontaire du matériel | Qualification des registres |
| Contexte LLM incomplet | Diagnostic erroné | Résultats structurés et provenance |
| Timeout réseau | Opération incertaine | Pas de rejeu automatique |
| Modèle trop petit | Mauvaise interprétation | Comparaison de plusieurs modèles |
| Fuite de données | Exposition du firmware | Isolation réseau |
| Hallucination | Faux constat de sécurité | Exigence de preuves vérifiables |

---

# 16\. Décisions d'architecture recommandées

Les décisions suivantes constituent la base de référence du POC.

| Domaine | Décision |
| --- | --- |
| Nombre d'équipements | Trois équipements physiques |
| Serveur IA | ollama.cpp |
| Modèle | Qwen local |
| Interface IA | API compatible OpenAI |
| Orchestration | OpenCode |
| Transport OpenCode / MCP | STDIO local |
| Backend matériel | pyGdbClient |
| Serveur matériel | pyGdbServer |
| Communication client / serveur | RPC pyGdbToolkit existant |
| Interface physique | ST-Link / SWD |
| Cible initiale | STM32 Cortex-M |
| Langage du backend MCP | Python |
| Base de données | SQLite dans le POC |
| Format des constats | JSON |
| Rapports | Markdown |
| Sécurité | ToolGateway + ProtectionPolicy |
| Validation des actions | Approbation humaine |
| Accès GDB direct par LLM | Interdit |
| Accès Flash en écriture | Interdit dans le POC |

---

# 17\. Conclusion

L'architecture proposée permet de construire un environnement distribué d'audit et de diagnostic intelligent des équipements embarqués.

La séparation des trois équipements présente plusieurs avantages :

- Les ressources d'inférence sont indépendantes de l'environnement de debug.
- Le serveur matériel reste isolé de l'environnement IA.
- Le poste opérateur centralise les interactions et les analyses.
- Le modèle Qwen peut évoluer indépendamment du framework de debug.
- OpenCode fournit une interface agentique extensible.
- pyGdbToolkit conserve la maîtrise des opérations matérielles.

Le point essentiel de cette architecture est la complémentarité des technologies.

**OpenCode apporte la capacité d'orchestration et d'analyse logicielle.**

**Qwen apporte le raisonnement et l'interprétation des observations.**

**pyGdbToolkit apporte l'expertise de debug, l'accès au matériel et la maîtrise des opérations.**

L'intégration MCP constitue la frontière d'échange entre ces deux environnements.

Cette architecture doit permettre de développer un assistant capable de corréler les informations issues du code source et les observations d'un équipement physique, afin de faciliter l'identification des anomalies, l'analyse des défaillances et l'audit de sécurité.

La première étape concrète consiste à développer le serveur MCP sur le poste opérateur, en s'appuyant sur les interfaces existantes de pyGdbClient et en préservant intégralement les mécanismes de protection de pyGdbToolkit.

Ce composant constitue le socle technique de l'ensemble du projet.

---

# 18\. Références techniques

## pyGdbToolkit

- Documentation LLM : https://pygdbtoolkit--53.org.readthedocs.build/en/53/llm.html
- Dépôt GitHub : https://github.com/h2lab/pyGdbToolkit

## OpenCode

- Site officiel : https://opencode.ai/
- Documentation : https://docs.opencode.ai/
- Serveurs MCP : https://docs.opencode.ai/docs/mcp-servers/
- Modèles : https://docs.opencode.ai/docs/models/
- Agents : https://docs.opencode.ai/docs/agents/

## MCP

- Documentation officielle : https://modelcontextprotocol.io/
- Développement d'un serveur : https://modelcontextprotocol.io/docs/develop/build-server

## Ollama et runtimes compatibles

- Ollama : https://ollama.com/
- ollama.cpp : vérifier le dépôt et la version du runtime retenu dans l'environnement cible.
- API OpenAI-compatible : vérifier les endpoints effectivement implémentés par le runtime.

## Modèles Qwen

- Hugging Face : https://huggingface.co/Qwen
- Documentation Qwen : https://qwen.readthedocs.io/

