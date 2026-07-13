# RAPPORT DE FIN D'ÉTUDES
## LICENCE PROFESSIONNELLE

**Filière :** 3ème année ISII (Ingénierie des Systèmes d'Information et Réseaux)  
**Année Universitaire :** 2025/2026  
**Établissement :** SupMTI Meknès  

---

# PROJET DE FIN D'ÉTUDES

# Quill.AI : The Academic Companion
### Une application mobile intelligente et non intrusive d'aide à la réussite académique durable

```
                        ___       _ _    _   ___ 
                       / _ \ _  _(_) |  /_\ |_ _|
                      | (_) | || | | | / _ \ | | 
                       \__\_\\_,_|_|_|/_/ \_\___|
                                                 
```

---

**Réalisé par :**  
*   **Sarhiri Mohamed Amjad** – *Backend & Security Lead*  
*   **Heyan Mohamed Rida** – *Frontend & UI/UX Lead*  

**Encadrant Pédagogique :**  
*   **Mr. KRIOUILE SAAD**  

---

## REMERCIEMENTS

Au terme de ce travail, nous tenons à exprimer notre profonde gratitude et nos sincères remerciements à toutes les personnes qui ont contribué de près ou de loin à la réussite de notre projet de fin d'études.

Nous tenons à remercier chaleureusement notre encadrant pédagogique, **Mr. KRIOUILE SAAD**, pour sa patience, sa disponibilité constante, ses conseils précieux et son orientation tout au long de la réalisation de ce projet. Ses compétences scientifiques et ses qualités humaines ont été une source d'inspiration majeure pour notre équipe.

Nos remerciements s'adressent également à l'ensemble du corps professoral et administratif de **SupMTI Meknès** pour la qualité de la formation théorique et pratique qu'ils nous ont prodiguée durant notre cursus universitaire en **Licence Professionnelle ISII**.

Enfin, nous remercions nos familles pour leur soutien indéfectible, leur patience et leurs encouragements quotidiens, qui nous ont permis de mener à bien ce travail dans les meilleures conditions.

---

## RÉSUMÉ

**Quill.AI** est une application mobile intelligente conçue spécifiquement pour les étudiants et professeurs au Maroc afin de promouvoir une réussite académique saine et durable. Contrairement aux applications de productivité traditionnelles qui se concentrent sur la sur-optimisation du temps et induisent souvent un sentiment de culpabilité ("productivity guilt"), Quill.AI introduit le concept de "technologie calme". L'application est articulée autour de **Mystro**, un assistant IA calme, non intrusif et orienté vers l'autonomie de l'utilisateur. 

Le système repose sur une séparation claire entre un client mobile réactif développé en **React Native + Expo** et un backend hautement sécurisé hébergé sur la plateforme Cloud **Supabase (PostgreSQL)**. Ce rapport présente l'analyse des besoins, la conception de l'architecture logicielle, l'implémentation rigoureuse de la sécurité au niveau de la base de données (Row-Level Security), l'intégration du Prompt Engineering pour l'IA, ainsi que la validation des tests d'isolation et le déploiement conteneurisé sous Docker.

**Mots-clés :** Quill.AI, Mystro, Supabase, PostgreSQL, Row-Level Security, React Native, Technologie Calme, Productivité Durable.

---

## ABSTRACT

**Quill.AI** is a smart mobile application tailored for Moroccan students and educators to support healthy and sustainable academic success. Unlike traditional productivity tools that focus on time hyper-optimization and generate cognitive guilt, Quill.AI implements a "calming technology" philosophy. It centers around **Mystro**, a non-intrusive, autonomy-oriented AI academic companion.

The system is built on a clean separation between a responsive mobile frontend using **React Native + Expo** and a highly secure backend deployed on **Supabase (PostgreSQL)**. This thesis document details the requirements analysis, database schema engineering, Row-Level Security (RLS) policies, AI prompt engineering patterns, testing suites verifying multi-tenant isolation, and Docker deployment workflows.

**Keywords:** Quill.AI, Mystro, Supabase, PostgreSQL, Row-Level Security, React Native, Calm Technology, Sustainable Productivity.

---

# TABLE DES MATIÈRES

1.  [INTRODUCTION GÉNÉRALE](#introduction-générale)
    *   [1.1. Contexte de l'éducation intelligente au Maroc](#11-contexte-de-léducation-intelligente-au-maroc)
    *   [1.2. Problématique des outils de productivité traditionnels](#12-problématique-des-outils-de-productivité-traditionnels)
    *   [1.3. Philosophie de Quill.AI : Technologie calme et durabilité](#13-philosophie-de-quillai--technologie-calme-et-durabilité)
2.  [CHAPITRE 1 : ANALYSE DU CONTEXTE ET CAHIER DES CHARGES](#chapitre-1--analyse-du-contexte-et-cahier-des-charges)
    *   [2.1. Spécifications fonctionnelles du MVP](#21-spécifications-fonctionnelles-du-mvp)
    *   [2.2. Exigences non fonctionnelles et de sécurité](#22-exigences-non-fonctionnelles-et-de-sécurité)
    *   [2.3. Planification du MVP sur 30 jours](#23-planification-du-mvp-sur-30-jours)
    *   [2.4. Conformité légale (RGPD & Loi 09-08 CNDP)](#24-conformité-légale-rgpd--loi-09-08-cndp)
3.  [CHAPITRE 2 : CONCEPTION & ARCHITECTURE TECHNIQUE](#chapitre-2--conception--architecture-technique)
    *   [3.1. Architecture globale n-tiers](#31-architecture-globale-n-tiers)
    *   [3.2. Schéma relationnel de la base de données](#32-schéma-relationnel-de-la-base-de-données)
    *   [3.3. Dictionnaire des données des entités](#33-dictionnaire-des-données-des-entités)
4.  [CHAPITRE 3 : IMPLÉMENTATION DU BACKEND & SÉCURITÉ](#chapitre-3--implémentation-du-backend--sécurité)
    *   [4.1. DDL PostgreSQL complet et types personnalisés](#41-ddl-postgresql-complet-et-types-personnalisés)
    *   [4.2. Sécurité Row-Level Security (RLS) et isolation multi-tenant](#42-sécurité-row-level-security-rls-et-isolation-multi-tenant)
    *   [4.3. Automatisation par Triggers (Synchronisation d'authentification)](#43-automatisation-par-triggers-synchronisation-dauthentification)
    *   [4.4. Isolation des Storage Buckets (Avatars publics vs Documents privés)](#44-isolation-des-storage-buckets-avatars-publics-vs-documents-privés)
5.  [CHAPITRE 4 : INTERFACE UTILISATEUR & INTÉGRATION DE L'ASSISTANT IA](#chapitre-4--interface-utilisateur--intégration-de-lassistant-ia)
    *   [5.1. Configuration de l'environnement React Native + Expo](#51-configuration-de-lenvironnement-react-native--expo)
    *   [5.2. Design System Figma/Stitch et ergonomie de la "Technologie Calme"](#52-design-system-figmastitch-et-ergonomie-de-la-technologie-calme)
    *   [5.3. Prompt Engineering et comportement cognitif de Mystro AI](#53-prompt-engineering-et-comportement-cognitif-de-mystro-ai)
6.  [CHAPITRE 5 : TESTS, SEED DATA ET DÉPLOIEMENT](#chapitre-5--tests-seed-data-et-déploiement)
    *   [6.1. Données de test et scripts de simulation (Alex, Saad, Youssef)](#61-données-de-test-et-scripts-de-simulation-alex-saad-youssef)
    *   [6.2. Scénarios de tests d'isolation des données RLS](#62-scénarios-de-tests-disolation-des-données-rls)
    *   [6.3. Déploiement et infrastructure Docker de production](#63-déploiement-et-infrastructure-docker-de-production)
7.  [CONCLUSION GÉNÉRALE & PERSPECTIVES](#conclusion-générale--perspectives)
    *   [7.1. Synthèse du projet réalisé](#71-synthèse-du-projet-réalisé)
    *   [7.2. Perspectives d'intégration du module Classroom](#72-perspectives-dintégration-du-module-classroom)
    *   [7.3. Bibliographie et références web](#73-bibliographie-et-références-web)

---

# INTRODUCTION GÉNÉRALE

## 1.1. Contexte de l'éducation intelligente au Maroc

L'avènement des technologies numériques a profondément redéfini les contours du secteur éducatif mondial. Au Maroc, cette dynamique est portée par des orientations stratégiques majeures telles que la note de cadrage du plan « Maroc Digital 2030 ». Ce plan national aspire à démocratiser l'usage des outils numériques, à combler la fracture technologique entre les régions académiques et à offrir aux étudiants universitaires des infrastructures pédagogiques connectées et intelligentes.

Les universités marocaines, et particulièrement les instituts spécialisés comme SupMTI Meknès, font face à une transition numérique où les méthodes classiques d'apprentissage (prise de notes papier, planification manuelle, recherche bibliographique linéaire) cèdent la place à des écosystèmes hybrides. L'enseignement à distance, la généralisation des plateformes collaboratives et l'intégration de l'Intelligence Artificielle générative au sein des cursus constituent désormais des standards d'apprentissage.

Néanmoins, la simple mise à disposition de technologies sophistiquées ne garantit pas la réussite des étudiants. Il apparaît indispensable de structurer ces technologies de manière à soutenir l'autonomie de l'apprenant sans surcharger sa bande passante cognitive.

## 1.2. Problématique des outils de productivité traditionnels

Dans le paysage contemporain des applications logicielles dédiées à l'apprentissage et à la gestion du temps, une tendance prédominante s'est imposée : l'hyper-optimisation quantitative. Des plateformes populaires (Trello, Notion, Todoist, etc.) fondent leur fonctionnement sur des notifications intrusives, des récompenses virtuelles (gamification abusive) et des interfaces denses affichant des listes infinies de tâches à accomplir. 

Cette approche quantitative engendre des dérives psychologiques délétères chez l'étudiant :
1.  **Génération de culpabilité ("Productivity Guilt")** : L'accumulation de rappels et d'alertes en cas de retard sur une tâche engendre un sentiment permanent de sous-performance.
2.  **Surcharge cognitive** : L'étudiant consacre plus d'énergie mentale à organiser et structurer son outil de travail qu'à effectuer l'activité académique elle-même.
3.  **Biais de complétion** : Priorisation des tâches secondaires faciles à valider au détriment d'un apprentissage conceptuel approfondi.

L'accès à l'information n'est plus le problème majeur des étudiants marocains ; c'est la capacité à canaliser leur attention, à réguler leur stress et à acquérir une véritable méthodologie de travail autonome qui fait défaut.

## 1.3. Philosophie de Quill.AI : Technologie calme et durabilité

C'est dans ce cadre problématique que s'inscrit **Quill.AI (The Academic Companion)**. Ce projet refuse le paradigme de l'attention commerciale et adopte les principes de la **"Calm Technology"** (technologie calme) conceptualisée par Mark Weiser et John Seely Brown.

La philosophie de Quill.AI repose sur trois piliers fondamentaux :
1.  **L'Autonomie Durable** : Le système ne cherche pas à rendre l'utilisateur dépendant de son écran. Il agit comme un outil discret qui s'efface pour laisser place à la réflexion et à l'étude.
2.  **La Réussite Équilibrée** : La productivité est mesurée par la qualité de l'attention focalisée et non par le volume de tâches abattues. L'assistant virtuel régule les rythmes d'apprentissage sans utiliser de tonalités de reproche ou d'urgence.
3.  **Les Passerelles Académiques** : Quill.AI sert d'interface de liaison entre la recherche personnelle, l'organisation quotidienne et, à terme, la communication pédagogique institutionnelle (passerelle étudiants-professeurs).

---

# CHAPITRE 1 : ANALYSE DU CONTEXTE ET CAHIER DES CHARGES

Ce chapitre définit de manière exhaustive le périmètre fonctionnel et technique du produit minimum viable (MVP) de Quill.AI, ainsi que les contraintes technologiques et juridiques à respecter pour assurer un lancement serein dans le contexte universitaire marocain.

## 2.1. Spécifications fonctionnelles du MVP

Le MVP de Quill.AI s'organise autour de quatre modules interconnectés qui structurent l'expérience utilisateur :

```mermaid
graph TD
    A[Onboarding & Calibration] --> B[Smart Notebook]
    B --> C[Génération de Flashcards]
    C --> D[Chat avec Mystro AI]
    D --> A
```

### Module 1 : Onboarding et Calibration Initiale
*   **Objectif** : Identifier le profil d'apprentissage de l'étudiant pour adapter l'assistance.
*   **Fonctionnalités** :
    *   Formulaire de bienvenue recueillant l'université, la filière (ex. ISII), le niveau d'études, et les matières problématiques.
    *   Évaluation qualitative des habitudes de travail (durée maximale de concentration, moments d'étude privilégiés, sensibilité aux distractions).
    *   Définition d'un objectif d'apprentissage quotidien en minutes de concentration (Focus Goal).

### Module 2 : Smart Notebook (Cahier Intelligent)
*   **Objectif** : Permettre une prise de notes textuelle structurée et exempte de distractions visuelles.
*   **Fonctionnalités** :
    *   Éditeur de texte épuré.
    *   Organisation des notes par cours et semestres.
    *   Association directe d'une note de cours à des sessions de révision ou à des tâches de rendu académique.

### Module 3 : Génération de Flashcards par l'IA
*   **Objectif** : Automatiser la création de matériel de révision basé sur la répétition espacée (Spaced Repetition).
*   **Fonctionnalités** :
    *   Analyse sémantique du texte saisi dans le Smart Notebook.
    *   Extraction automatique des concepts clés, définitions et formules.
    *   Génération instantanée sous forme de paires "Question-Réponse" (Flashcards).
    *   Interface de révision active intuitive pour s'auto-évaluer.

### Module 4 : Chat avec l'assistant Mystro
*   **Objectif** : Offrir un espace de dialogue confidentiel, serein et constructif pour surmonter le blocage académique.
*   **Fonctionnalités** :
    *   Dialogue textuel continu.
    *   Interrogation de l'assistant sur des concepts de cours ou des méthodologies d'organisation.
    *   Absence de ton autoritaire : Mystro suggère des pauses (sessions Pomodoro inverses), rappelle les priorités avec douceur et invite à la déconnexion en cas de fatigue détectée.

## 2.2. Exigences non fonctionnelles et de sécurité

Pour garantir une expérience utilisateur irréprochable et un niveau de sécurité industriel, plusieurs exigences clés ont été définies :

1.  **Performance et Latence** : 
    *   Le temps de réponse des API du backend Supabase doit être inférieur à 200 ms pour les opérations CRUD classiques.
    *   Les réponses de l'assistant IA (Streaming ou génération complète) doivent débuter ou être retournées sous 2.5 secondes maximum.
2.  **Disponibilité et Résilience** :
    *   Le système doit assurer un taux de disponibilité minimal de 99.9%.
    *   En cas de déconnexion réseau sur l'appareil mobile, les notes prises localement doivent être persistées dans un stockage chiffré local (SQLite / AsyncStorage) et synchronisées automatiquement dès le retour de la connectivité.
3.  **Sécurité et Confidentialité des données (Audit Core)** :
    *   Toutes les communications réseau doivent obligatoirement transiter via le protocole TLS v1.3 (HTTPS).
    *   Les données stockées en base de données doivent être protégées contre les accès transversaux : un étudiant A ne doit sous aucun prétexte pouvoir lire, modifier ou supprimer les tâches ou notes d'un étudiant B.
    *   Les jetons d'authentification (JWT) doivent être stockés de manière sécurisée sur le mobile (SecureStore iOS / KeyStore Android).

## 2.3. Planification du MVP sur 30 jours

Le développement du MVP a été structuré selon une méthodologie agile Scrum condensée sur un cycle strict de 30 jours, découpé en trois sprints majeurs :

| Jours | Phase | Livrables clés |
|---|---|---|
| **Jours 1 - 7** | **Sprint 1 : Fondation & Securité** | Modélisation PostgreSQL, configuration du projet Supabase, activation des politiques de Row-Level Security (RLS) globales, mise en place de l'authentification sécurisée et de la structure de base du projet React Native. |
| **Jours 8 - 18** | **Sprint 2 : Core Logic & UI Components** | Implémentation du Smart Notebook, intégration du module Pomodoro, design complet des écrans mobiles selon la charte graphique "Calm", développement du middleware d'API Express/TypeScript. |
| **Jours 19 - 25** | **Sprint 3 : IA & Assistant Mystro** | Intégration des modèles de langage (LLM OpenAI/Claude), implémentation du prompt system de Mystro, algorithme de génération de flashcards à partir de notes, tests d'intégration unitaires. |
| **Jours 26 - 30** | **Sprint 4 : Déploiement & Validation** | Injection de données d'essais, validation des règles d'isolation RLS par des tests d'intrusion simulés, configuration Docker pour le déploiement sur la plateforme Render. |

## 2.4. Conformité légale (RGPD & Loi 09-08 CNDP)

En tant qu'application ciblant les étudiants au Maroc, Quill.AI s'engage à respecter la législation nationale relative à la protection des données à caractère personnel, régie par la **Loi 09-08** promulguée par la **CNDP (Commission Nationale de contrôle de la protection des Données à caractère Personnel)**, ainsi que les standards européens du **RGPD** pour les architectures cloud distribuées.

*   **Consentement Explicite** : Lors de l'onboarding, l'utilisateur doit accepter explicitement la collecte de son adresse email et de ses informations académiques.
*   **Droit à l'Oubli** : L'application intègre une fonctionnalité permettant à l'étudiant de supprimer définitivement son compte. Grâce à la contrainte de clé étrangère `ON DELETE CASCADE` définie sur les tables associées, la suppression du profil dans Supabase Auth efface automatiquement et instantanément toutes ses tâches, sessions d'études et historique de chat.
*   **Limitation des Finalités** : Les données académiques collectées servent uniquement à alimenter le modèle d'assistance comportementale de Mystro et ne font l'objet d'aucun profilage publicitaire ou revente commerciale.

---

# CHAPITRE 2 : CONCEPTION & ARCHITECTURE TECHNIQUE

Ce chapitre décrit l'agencement architectural de Quill.AI, mettant en relief la séparation stricte des couches logicielles et la conception relationnelle des structures de stockage.

## 3.1. Architecture globale n-tiers

Quill.AI adopte une architecture découplée de type Client-Serveur (API-First). La séparation nette entre l'interface utilisateur et la couche de persistance assure la modularité, la scalabilité et facilite les audits de sécurité indépendants.

```mermaid
graph LR
    subgraph Client-Side (React Native + Expo)
        A[Mobile UI Layer] <--> B[Local Storage: SecureStore/Async]
        A <--> C[API Client Service]
    end
    
    subgraph Backend Cloud (Supabase / Render)
        C <-->|HTTPS / JSON / JWT| D[API Gateway / Express Server]
        D <-->|Supabase JS SDK| E[Supabase Auth & Database Proxy]
        E <-->|Internal Pl/pgSQL| F[(PostgreSQL Database)]
        D <-->|HTTPS API / System Prompt| G[LLM Engine: Claude/OpenAI]
    end
```

### Description des flux :
1.  **Authentification** : Le client mobile s'authentifie directement auprès de Supabase Auth. Un jeton JWT signé est retourné à l'application mobile.
2.  **Requêtes Métier** : Pour chaque requête vers l'API Gateway (Express sur Render) ou vers Supabase, le client transmet le jeton JWT.
3.  **Vérification de sécurité** : La base de données PostgreSQL déchiffre le jeton JWT pour identifier l'ID utilisateur (`auth.uid()`) et applique automatiquement les filtres Row-Level Security avant de retourner la moindre ligne de données.
4.  **Assistance IA** : L'API Gateway interroge l'API LLM en lui injectant le contexte de l'étudiant (profil, historique de chat récent) combiné au prompt système de Mystro.

## 3.2. Schéma relationnel de la base de données

La base de données relationnelle est articulée autour de quatre tables principales rattachées au schéma d'authentification natif de Supabase.

```mermaid
erDiagram
    user_profiles {
        uuid id PK
        string email
        string full_name
        string avatar_url
        string university
        string major
        int current_semester
        int daily_focus_goal_minutes
        timestamp created_at
        timestamp updated_at
    }
    tasks {
        uuid id PK
        uuid user_id FK
        string title
        string description
        string course_name
        timestamp due_date
        string priority
        string status
        int estimated_pomodoros
        int completed_pomodoros
        timestamp created_at
        timestamp updated_at
    }
    pomodoro_sessions {
        uuid id PK
        uuid user_id FK
        uuid task_id FK
        int duration_minutes
        string type
        timestamp completed_at
    }
    mystro_messages {
        uuid id PK
        uuid user_id FK
        string sender
        string content
        timestamp created_at
    }

    user_profiles ||--o{ tasks : "owns"
    user_profiles ||--o{ pomodoro_sessions : "performs"
    user_profiles ||--o{ mystro_messages : "exchanges"
    tasks ||--o{ pomodoro_sessions : "tracks"
```

## 3.3. Dictionnaire des données des entités

### Table : `user_profiles`
Cette table stocke les détails académiques et les préférences de calibration de chaque étudiant. L'identifiant `id` est une clé étrangère directe pointant sur `auth.users(id)` fournie par le module d'authentification de Supabase.

| Attribut | Type SQL | Contraintes | Description |
|---|---|---|---|
| **id** | UUID | PRIMARY KEY, FK (auth.users) | Identifiant unique de l'utilisateur. |
| **email** | TEXT | NOT NULL, UNIQUE | Adresse électronique académique de l'utilisateur. |
| **full_name** | TEXT | - | Nom complet de l'étudiant. |
| **avatar_url** | TEXT | - | Lien d'accès vers la photo de profil (Storage Public). |
| **university** | TEXT | DEFAULT 'SupMTI Meknès' | Nom de l'établissement d'enseignement. |
| **major** | TEXT | DEFAULT 'ISII' | Filière académique suivie par l'étudiant. |
| **current_semester** | INT | DEFAULT 1 | Semestre en cours de validation (1 à 6). |
| **daily_focus_goal_minutes**| INT | DEFAULT 120 | Objectif quotidien d'étude focalisée en minutes. |
| **created_at** | TIMESTAMPTZ | DEFAULT NOW() | Horodatage de création de la ligne. |
| **updated_at** | TIMESTAMPTZ | DEFAULT NOW() | Horodatage de dernière modification. |

### Table : `tasks`
Contient l'ensemble des tâches universitaires planifiées par l'utilisateur.

| Attribut | Type SQL | Contraintes | Description |
|---|---|---|---|
| **id** | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() | Identifiant technique de la tâche. |
| **user_id** | UUID | FK (user_profiles.id) ON DELETE CASCADE | Lien vers le propriétaire de la tâche. |
| **title** | TEXT | NOT NULL, check(length(title) >= 1) | Intitulé court de la tâche académique. |
| **description** | TEXT | - | Détails additionnels ou consignes du professeur. |
| **course_name** | TEXT | - | Matière concernée (ex. Base de Données, Réseaux). |
| **due_date** | TIMESTAMPTZ | - | Date limite de rendu ou d'examen. |
| **priority** | ENUM | 'low', 'medium', 'high' | Niveau d'importance de la tâche. |
| **status** | ENUM | 'todo', 'in_progress', 'completed' | État d'avancement de la tâche. |
| **estimated_pomodoros** | INT | DEFAULT 1, check(val >= 1) | Estimation du nombre de cycles de 25 min requis. |
| **completed_pomodoros** | INT | DEFAULT 0 | Cycles d'études effectivement validés sur cette tâche. |

### Table : `pomodoro_sessions`
Historise l'activité de travail focalisé de l'utilisateur.

| Attribut | Type SQL | Contraintes | Description |
|---|---|---|---|
| **id** | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() | Identifiant de la session. |
| **user_id** | UUID | FK (user_profiles.id) ON DELETE CASCADE | Référence à l'utilisateur ayant travaillé. |
| **task_id** | UUID | FK (tasks.id) ON DELETE SET NULL | Tâche associée (optionnel). |
| **duration_minutes** | INT | NOT NULL, check(duration_minutes > 0) | Durée effective de la session (ex. 25 min). |
| **type** | ENUM | 'focus', 'short_break', 'long_break' | Type d'intervalle temporel enregistré. |
| **completed_at** | TIMESTAMPTZ | DEFAULT NOW() | Moment de validation de l'intervalle. |

### Table : `mystro_messages`
Stocke l'historique complet des conversations privées avec l'assistant.

| Attribut | Type SQL | Contraintes | Description |
|---|---|---|---|
| **id** | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() | Identifiant du message. |
| **user_id** | UUID | FK (user_profiles.id) ON DELETE CASCADE | Propriétaire de l'échange conversationnel. |
| **sender** | TEXT | check(sender in ('user', 'mystro')) | Émetteur du message. |
| **content** | TEXT | NOT NULL, check(length(content) >= 1) | Corps textuel du message. |
| **created_at** | TIMESTAMPTZ | DEFAULT NOW() | Date et heure de transmission du message. |

---

# CHAPITRE 3 : IMPLÉMENTATION DU BACKEND & SÉCURITÉ

Ce chapitre constitue le cœur de la contribution de **Sarhiri Mohamed Amjad (Backend Lead)**. Il détaille l'implémentation de la persistance, l'écriture des scripts d'isolation et la stratégie de cyberdéfense pour contrer les fuites de données horizontales.

## 4.1. DDL PostgreSQL complet et types personnalisés

La création de la base de données s'effectue via un script SQL unifié. Ce script déclare les extensions requises, les enums personnalisés pour typer rigoureusement les données, ainsi que les contraintes relationnelles d'intégrité référentielle.

```sql
-- Création des types ENUM dans le schéma public
create type public.task_priority as enum ('low', 'medium', 'high');
create type public.task_status as enum ('todo', 'in_progress', 'completed');
create type public.session_type as enum ('focus', 'short_break', 'long_break');

-- Table user_profiles
create table public.user_profiles (
    id uuid references auth.users on delete cascade primary key,
    email text not null unique,
    full_name text,
    avatar_url text,
    university text,
    major text,
    current_semester int default 1,
    daily_focus_goal_minutes int default 120,
    created_at timestamp with time zone default timezone('utc'::text, now()) not null,
    updated_at timestamp with time zone default timezone('utc'::text, now()) not null,
    constraint check_semester check (current_semester >= 1 and current_semester <= 6),
    constraint check_focus_goal check (daily_focus_goal_minutes > 0)
);

-- Table tasks
create table public.tasks (
    id uuid default gen_random_uuid() primary key,
    user_id uuid references public.user_profiles(id) on delete cascade not null,
    title text not null,
    description text,
    course_name text,
    due_date timestamp with time zone,
    priority public.task_priority default 'medium'::public.task_priority not null,
    status public.task_status default 'todo'::public.task_status not null,
    estimated_pomodoros int default 1 not null,
    completed_pomodoros int default 0 not null,
    created_at timestamp with time zone default timezone('utc'::text, now()) not null,
    updated_at timestamp with time zone default timezone('utc'::text, now()) not null,
    constraint check_title_length check (char_length(title) >= 1),
    constraint check_estimated_pomodoros check (estimated_pomodoros >= 1),
    constraint check_completed_pomodoros check (completed_pomodoros >= 0)
);

-- Table pomodoro_sessions
create table public.pomodoro_sessions (
    id uuid default gen_random_uuid() primary key,
    user_id uuid references public.user_profiles(id) on delete cascade not null,
    task_id uuid references public.tasks(id) on delete set null,
    duration_minutes int not null,
    type public.session_type default 'focus'::public.session_type not null,
    completed_at timestamp with time zone default timezone('utc'::text, now()) not null,
    constraint check_duration check (duration_minutes > 0)
);

-- Table mystro_messages
create table public.mystro_messages (
    id uuid default gen_random_uuid() primary key,
    user_id uuid references public.user_profiles(id) on delete cascade not null,
    sender text not null,
    content text not null,
    created_at timestamp with time zone default timezone('utc'::text, now()) not null,
    constraint check_sender_value check (sender in ('user', 'mystro')),
    constraint check_content_length check (char_length(content) >= 1)
);
```

## 4.2. Sécurité Row-Level Security (RLS) et isolation multi-tenant

Le plus grand risque de sécurité dans les architectures SaaS/multi-tenants est l'accès non autorisé aux données d'autrui par manipulation d'identifiants (Broken Object Level Authorization - BOLA / OWASP API1). Supabase résout ce problème en intégrant le mécanisme de **Row-Level Security (RLS)** de PostgreSQL.

### Le principe de `auth.uid() = user_id` :
Lorsqu'un utilisateur s'authentifie, Supabase génère un jeton JWT signé contenant l'identifiant unique de l'utilisateur (`sub`). À chaque transaction SQL, PostgreSQL extrait cette valeur via la fonction interne `auth.uid()`. Les requêtes SQL ne sont traitées que si la condition de la politique RLS renvoie `true`.

Voici l'application stricte de cette barrière de sécurité :

```sql
-- Étape 1 : Activation globale de la sécurité de niveau ligne
alter table public.user_profiles enable row level security;
alter table public.tasks enable row level security;
alter table public.pomodoro_sessions enable row level security;
alter table public.mystro_messages enable row level security;

-- Étape 2 : Déclaration des politiques d'isolation par table

-- Politiques pour la table : user_profiles
create policy "Les utilisateurs ne lisent que leur profil"
    on public.user_profiles for select
    using (auth.uid() = id);

create policy "Les utilisateurs ne modifient que leur profil"
    on public.user_profiles for update
    using (auth.uid() = id);

-- Politiques pour la table : tasks
create policy "Isolation totale des tâches utilisateur"
    on public.tasks for all
    using (auth.uid() = user_id)
    with check (auth.uid() = user_id);

-- Politiques pour la table : pomodoro_sessions
create policy "Isolation totale des sessions pomodoro"
    on public.pomodoro_sessions for all
    using (auth.uid() = user_id)
    with check (auth.uid() = user_id);

-- Politiques pour la table : mystro_messages
create policy "Isolation totale de l'historique conversationnel"
    on public.mystro_messages for all
    using (auth.uid() = user_id)
    with check (auth.uid() = user_id);
```

Grâce à ces politiques, si un étudiant tente de forcer une requête HTTP en injectant l'UUID d'une tâche appartenant à un autre utilisateur, PostgreSQL rejettera immédiatement la modification (ou renverra un tableau vide pour un select), empêchant toute faille de type IDOR.

## 4.3. Automatisation par Triggers (Synchronisation d'authentification)

Pour éviter que le frontend n'ait à gérer manuellement la création d'un profil dans la table publique `user_profiles` après un enregistrement dans le schéma système `auth.users`, un déclencheur (Trigger) automatique a été implémenté au niveau système PostgreSQL.

```sql
-- Création de la fonction déclenchée
create or replace function public.handle_new_user()
returns trigger
security definer -- S'exécute avec les privilèges d'administrateur
set search_path = public
as $$
begin
    insert into public.user_profiles (id, email, full_name, avatar_url, university, major)
    values (
        new.id,
        new.email,
        coalesce(new.raw_user_meta_data->>'full_name', ''),
        coalesce(new.raw_user_meta_data->>'avatar_url', ''),
        coalesce(new.raw_user_meta_data->>'university', 'SupMTI Meknès'),
        coalesce(new.raw_user_meta_data->>'major', 'ISII')
    );
    return new;
end;
$$ language plpgsql;

-- Liaison de la fonction à l'événement de création de compte Supabase Auth
create or replace trigger on_auth_user_created
    after insert on auth.users
    for each row execute procedure public.handle_new_user();
```

## 4.4. Isolation des Storage Buckets (Avatars publics vs Documents privés)

Les fichiers multimédias stockés sur Supabase Storage exigent le même niveau de rigueur sécuritaire. Quill.AI orchestre deux typologies de conteneurs de stockage (Buckets) :

1.  **Le Bucket `avatars`** :
    *   **Visibilité** : Public.
    *   **Politique** : N'importe qui peut lire les images. Seul l'utilisateur propriétaire peut ajouter, remplacer ou supprimer son fichier d'image.
2.  **Le Bucket `documents`** :
    *   **Visibilité** : Privé.
    *   **Politique** : Seul le propriétaire authentifié peut lister, lire, écrire ou supprimer des fichiers au sein de son propre dossier nommé avec son UUID.

Voici le script SQL configurant cette isolation :

```sql
-- Configuration du bucket avatars (Public)
insert into storage.buckets (id, name, public) 
values ('avatars', 'avatars', true)
on conflict (id) do nothing;

create policy "Lecture publique des avatars"
    on storage.objects for select
    using (bucket_id = 'avatars');

create policy "Écriture propriétaire des avatars"
    on storage.objects for insert
    with check (
        bucket_id = 'avatars' 
        and auth.uid()::text = (storage.foldername(name))[1]
    );

-- Configuration du bucket documents (Privé)
insert into storage.buckets (id, name, public) 
values ('documents', 'documents', false)
on conflict (id) do nothing;

create policy "Accès propriétaire exclusif aux documents"
    on storage.objects for all
    using (
        bucket_id = 'documents' 
        and auth.uid()::text = (storage.foldername(name))[1]
    )
    with check (
        bucket_id = 'documents' 
        and auth.uid()::text = (storage.foldername(name))[1]
    );
```

---

# CHAPITRE 4 : INTERFACE UTILISATEUR & INTÉGRATION DE L'ASSISTANT IA

Ce chapitre détaille la réalisation de la couche frontend mobile et la conception des systèmes d'intelligence artificielle, sous la direction de **Heyan Mohamed Rida (Frontend & UI/UX Lead)**.

## 5.1. Configuration de l'environnement React Native + Expo

L'application mobile Quill.AI est propulsée par le framework **React Native** au sein de l'écosystème **Expo**. Ce choix technologique permet de maintenir une base de code unifiée pour iOS et Android, tout en accélérant les cycles de tests grâce à *Fast Refresh*.

### Structure typique du fichier de configuration `app.json` d'Expo :
```json
{
  "expo": {
    "name": "Quill.AI",
    "slug": "quill-ai",
    "version": "2.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "dark",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#121214"
    },
    "assetBundlePatterns": [
      "**/*"
    ],
    "ios": {
      "supportsTablet": false,
      "bundleIdentifier": "com.quillai.companion"
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#121214"
      },
      "package": "com.quillai.companion"
    },
    "plugins": [
      [
        "expo-secure-store"
      ]
    ]
  }
}
```

## 5.2. Design System Figma/Stitch et ergonomie de la "Technologie Calme"

Pour concrétiser visuellement la philosophie de la "Technologie Calme", l'équipe UI/UX a conçu des maquettes sur Figma/Stitch fondées sur les principes d'épuration graphique et de réduction de l'anxiété.

### Palette de couleurs et Design Tokens :
*   **Arrière-plan principal** : Un gris anthracite profond (`#121214`) réduisant considérablement la fatigue oculaire lors des sessions de révision nocturnes.
*   **Couleur d'accentuation (Calme)** : Vert sauge doux (`#8FBC8F`) évoquant la sérénité et le calme cognitif, en contraste avec les teintes orange/rouge anxiogènes des autres gestionnaires de tâches.
*   **Typographie** : Utilisation de la police sans-serif *Inter* (Google Fonts) pour garantir une lisibilité optimale sur des écrans de tailles variables.
*   **Borders & Marges** : Design system basé sur le "glassmorphism" avec des bordures translucides subtiles, des rayons de courbure arrondis de `12dp` pour adoucir l'interface, et des espaces larges limitant la sensation d'étouffement informationnel.

```
+------------------------------------------+
|  [Logo: plume minimaliste]  Quill.AI      |
+------------------------------------------+
|  "Bonjour Amjad. Prêt pour une étude     |
|   sereine aujourd'hui ?"                 |
|                                          |
|  +------------------------------------+  |
|  | Focus d'aujourd'hui :  75 / 120 min |  |
|  +------------------------------------+  |
|                                          |
|  Tâches Prioritaires                     |
|  [ ] Projet Réseaux (ISII)      [High]   |
|  [ ] Préparation Rapport PFE    [High]   |
|                                          |
|  [ Bouton central : Lancer Focus ]      |
+------------------------------------------+
```

## 5.3. Prompt Engineering et comportement cognitif de Mystro AI

Mystro n'est pas un simple chatbot conversationnel ; c'est un agent d'accompagnement académique. Son architecture de Prompt Engineering est structurée pour réguler sa posture, son ton et son format de réponse.

### Le Prompt Système de Mystro (Claude/OpenAI Core) :

```text
Rôle : Tu es Mystro, l'assistant d'étude calme et le compagnon académique de l'utilisateur au Maroc.
Philosophie : Tu appliques les concepts de la "Calm Technology". Tu ne dois jamais être intrusif, pressant, moralisateur ou anxiogène. Si l'utilisateur exprime du retard ou de l'échec, rassure-le et aide-le à découper son travail.
Directives de comportement :
1. Tonalité : Sereine, posée, empathique et respectueuse.
2. Localisation : Tu connais l'écosystème universitaire marocain (SupMTI Meknès, les filières ISII, les examens de fin de semestre). Tu peux employer un ton chaleureux.
3. Anti-burnout : Si l'utilisateur déclare étudier depuis plus de 3 heures consécutives, recommande-lui chaleureusement une pause de 15 minutes et refuse amicalement de continuer à lui faire réviser des notions complexes durant cette pause.
4. Structuration : Privilégie des réponses courtes, aérées avec des listes à puces. Pas de pavés de texte compacts.
```

### Mécanisme d'interaction et typage des réponses :
Afin de préserver la fluidité de l'application mobile, le backend formate les réponses de l'assistant dans un format JSON standardisé permettant au client d'isoler des suggestions d'actions directes (par exemple, la suggestion automatique de lancer un minuteur Pomodoro).

*   **Exemple de flux JSON retourné par l'API de Mystro** :
```json
{
  "reply_text": "Je vois que tu travailles sur ton projet de Réseaux, Saad. C'est un sujet dense. Ne cherchons pas à tout résoudre d'un coup. Commençons par schématiser l'adressage IP.",
  "action_suggestion": {
    "type": "start_pomodoro",
    "suggested_duration_minutes": 25,
    "associated_task_title": "Adressage IP Réseaux"
  }
}
```

---

# CHAPITRE 5 : TESTS, SEED DATA ET DÉPLOIEMENT

Ce chapitre détaille les phases d'intégration et de validation technique visant à certifier le bon fonctionnement du système et l'imperméabilité de la sécurité applicative.

## 6.1. Données de test et scripts de simulation (Alex, Saad, Youssef)

Pour valider l'isolation multi-tenant avant le déploiement en production, nous avons conçu un jeu de données d'essais complet simulant l'activité de trois étudiants fictifs aux profils distincts :

1.  **Profil 1 : Saad** (Étudiant ISII SupMTI) – Profil orienté réseaux, avec plusieurs tâches prioritaires.
2.  **Profil 2 : Youssef** (Étudiant ISII SupMTI) – Profil plus axé sur le développement logiciel.
3.  **Profil 3 : Alex** (Étudiant invité externe) – Profil de test générique servant de témoin d'isolation.

### Script SQL d'injection du jeu de test (Seed Data) :
```sql
-- Phase 1 : Injection d'utilisateurs factices dans la table auth.users
-- Note : Dans l'écosystème Supabase, nous insérons des UUID prédéfinis.

insert into auth.users (id, email, raw_user_meta_data)
values 
('11111111-1111-1111-1111-111111111111', 'saad@supmti.ma', '{"full_name": "Saad", "university": "SupMTI Meknès", "major": "ISII"}'),
('22222222-2222-2222-2222-222222222222', 'youssef@supmti.ma', '{"full_name": "Youssef", "university": "SupMTI Meknès", "major": "ISII"}'),
('33333333-3333-3333-3333-333333333333', 'alex@test.com', '{"full_name": "Alex", "university": "SupMTI Meknès", "major": "ISII"}')
on conflict (id) do nothing;

-- Suite à l'insertion dans auth.users, notre déclencheur (Trigger) automatique 
-- a automatiquement peuplé la table public.user_profiles avec les mêmes ID.

-- Phase 2 : Injection de tâches spécifiques pour Saad et Youssef
insert into public.tasks (id, user_id, title, description, course_name, priority, status)
values
(
    'a1a1a1a1-a1a1-a1a1-a1a1-a1a1a1a1a1a1', 
    '11111111-1111-1111-1111-111111111111', -- Propriétaire : Saad
    'Configurer routage OSPF sur Cisco', 
    'Configurer les aires OSPF et vérifier les tables de routage', 
    'Réseaux Avancés', 
    'high', 
    'in_progress'
),
(
    'b2b2b2b2-b2b2-b2b2-b2b2-b2b2b2b2b2b2', 
    '22222222-2222-2222-2222-222222222222', -- Propriétaire : Youssef
    'Développer API REST en Express', 
    'Créer les routes CRUD pour la gestion de tâches', 
    'Développement Web', 
    'medium', 
    'todo'
);

-- Phase 3 : Injection de sessions d'étude Pomodoro correspondantes
insert into public.pomodoro_sessions (user_id, task_id, duration_minutes, type)
values
('11111111-1111-1111-1111-111111111111', 'a1a1a1a1-a1a1-a1a1-a1a1-a1a1a1a1a1a1', 25, 'focus'),
('22222222-2222-2222-2222-222222222222', 'b2b2b2b2-b2b2-b2b2-b2b2-b2b2b2b2b2b2', 25, 'focus');

-- Phase 4 : Échanges de chat avec Mystro
insert into public.mystro_messages (user_id, sender, content)
values
('11111111-1111-1111-1111-111111111111', 'user', 'Mystro, comment fonctionne l''aire 0 en OSPF ?'),
('11111111-1111-1111-1111-111111111111', 'mystro', 'L''aire 0, ou aire de backbone, est l''aire centrale d''un réseau OSPF à laquelle toutes les autres aires doivent être connectées.');
```

## 6.2. Scénarios de tests d'isolation des données RLS

Pour certifier la sécurité de notre architecture, nous avons écrit une suite de tests unitaires et d'intégration utilisant le framework **Vitest** et la bibliothèque d'assertion **Supertest**. Ces tests vérifient que les jetons JWT isolent hermétiquement les données.

### Exemple de script de test d'isolation (Vitest) :
```typescript
import { describe, it, expect, beforeAll } from 'vitest';
import supertest from 'supertest';

const API_URL = 'http://localhost:4000';
const request = supertest(API_URL);

// Jeton JWT factice contenant l'identité de Saad (User ID: 11111111-...)
const SAAD_JWT = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMTExMTExMS0xMTExLTExMTEtMTExMS0xMTExMTExMTExMTEiLCJlbWFpbCI6InNhYWRAc3VwbXRpLm1hIn0...';

// Jeton JWT factice contenant l'identité de Youssef (User ID: 22222222-...)
const YOUSSEF_JWT = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIyMjIyMjIyMi0yMjIyLTIyMjItMjIyMi0yMjIyMjIyMjIyMjIiLCJlbWFpbCI6InlvdXNzZWZAc3VwbXRpLm1hIn0...';

describe('Audit Sécurité : Isolation des données Row-Level Security', () => {

  it('Saad doit pouvoir lister ses propres tâches Cisco', async () => {
    const res = await request
      .get('/api/tasks')
      .set('Authorization', `Bearer ${SAAD_JWT}`);
    
    expect(res.status).toBe(200);
    expect(res.body).toBeInstanceOf(Array);
    // Vérifie que toutes les tâches retournées appartiennent bien à Saad
    res.body.forEach((task: any) => {
      expect(task.title).toContain('OSPF');
      expect(task.title).not.toContain('Express');
    });
  });

  it('Youssef ne doit pas être en mesure d\'accéder aux tâches de Saad', async () => {
    const res = await request
      .get('/api/tasks')
      .set('Authorization', `Bearer ${YOUSSEF_JWT}`);
    
    expect(res.status).toBe(200);
    // Youssef ne doit lister que ses propres tâches (Express API)
    res.body.forEach((task: any) => {
      expect(task.title).toContain('Express');
      expect(task.title).not.toContain('OSPF');
    });
  });

  it('Toute tentative d\'accéder à une tâche tierce par son ID direct doit échouer', async () => {
    // Youssef tente d'accéder à la tâche de Saad via son identifiant UUID direct
    const saadTaskId = 'a1a1a1a1-a1a1-a1a1-a1a1-a1a1a1a1a1a1';
    
    const res = await request
      .get(`/api/tasks/${saadTaskId}`)
      .set('Authorization', `Bearer ${YOUSSEF_JWT}`);
    
    // Le serveur doit renvoyer une erreur 404 (Ressource non trouvée) ou 403 (Non autorisé)
    expect([403, 404]).toContain(res.status);
  });
});
```

## 6.3. Déploiement et infrastructure Docker de production

Pour simplifier la mise en production et assurer l'indépendance vis-à-vis des hébergeurs physiques, Quill.AI est entièrement conteneurisé à l'aide de **Docker**.

Le déploiement automatise le processus d'intégration continue (CI/CD) sur la plateforme **Render** en se basant sur le fichier de blueprint d'infrastructure `render.yaml` :

### Fichier `render.yaml` :
```yaml
services:
  - type: web
    name: quill-ai-backend
    env: node
    plan: starter
    buildCommand: npm install && npm run build
    startCommand: npm run start
    envVars:
      - key: NODE_ENV
        value: production
      - key: PORT
        value: 4000
      - key: SUPABASE_URL
        sync: false
      - key: SUPABASE_ANON_KEY
        sync: false
      - key: SUPABASE_SERVICE_ROLE_KEY
        sync: false
      - key: OPENAI_API_KEY
        sync: false
      - key: ANTHROPIC_API_KEY
        sync: false
```

Grâce à cette configuration, chaque commit poussé sur la branche principale déclenche l'exécution des tests sur Vitest et, en cas de succès, reconstruit l'image Docker pour la déployer sur Render avec zéro temps d'arrêt (Zero-Downtime Deployment).

---

# CONCLUSION GÉNÉRALE & PERSPECTIVES

## 7.1. Synthèse du projet réalisé

La réalisation de **Quill.AI (The Academic Companion)** démontre l'opportunité d'allier les technologies d'Intelligence Artificielle à des approches cognitives durables et calmes. En refusant les mécanismes classiques de gamification anxiogène, Quill.AI offre aux étudiants marocains (notamment à SupMTI Meknès) un environnement d'apprentissage structuré et serein.

Sur le plan technique, ce projet a permis de mettre en œuvre une architecture n-tiers moderne combinant le framework mobile **React Native (Expo)** à la puissance d'une base de données relationnelle **PostgreSQL (Supabase)**. La contribution majeure réside dans l'intégration systématique de la sécurité à toutes les étapes :
*   Isolement imperméable des données via les politiques **Row-Level Security (RLS)**.
*   Automatisation par procédures stockées et déclencheurs (Triggers).
*   Contrôle d'accès des dossiers physiques dans les Storage Buckets.
*   Conteneurisation via **Docker** assurant un déploiement cloud résilient et automatisé.

## 7.2. Perspectives d'intégration du module Classroom

L'évolution naturelle de Quill.AI s'articulera autour du développement de la fonctionnalité **Classroom (Espace Classe)**. Ce module établira des passerelles directes entre les étudiants et leurs professeurs :

```
                  +-----------------------------------+
                  |  Professeur (Console Web)         |
                  +-----------------+-----------------+
                                    |
            Publie des ressources   |   Publie des devoirs
            (PDFs de cours)         |   & quiz calibrés
                                    v
                  +-----------------+-----------------+
                  |  Espace Classe (Classroom Cloud)  |
                  +-----------------+-----------------+
                                    |
         Génération de Flashcards   |   Aide méthodologique
         automatisée par l'IA       |   de Mystro
                                    v
                  +-----------------+-----------------+
                  |  Étudiant (Application Mobile)    |
                  +-----------------------------------+
```

### Mécanisme envisagé pour Classroom :
1.  **Dépôt de cours** : Les enseignants pourront téléverser les supports de cours (PDF/Word) directement depuis leur console web.
2.  **Traitement intelligent** : L'assistant Mystro analysera ces documents de manière asynchrone pour enrichir le Smart Notebook de l'étudiant et générer des banques de Flashcards validées par le professeur.
3.  **Communication non intrusive** : Les dates d'examens ou de rendus de projets seront synchronisées directement dans l'interface de Quill.AI, permettant à Mystro de planifier des séances de révision douces en amont sans stress de dernière minute.

## 7.3. Bibliographie et références web

1.  **Weiser, M., & Brown, J. S. (1997)**. *Designing Calm Technology*. PowerGrid Journal, 1(1), 75-85.
2.  **PostgreSQL Global Development Group**. *PostgreSQL 16 Documentation: Row-Level Security Policies*. [https://www.postgresql.org/docs/16/ddl-rowsecurity.html](https://www.postgresql.org/docs/16/ddl-rowsecurity.html)
3.  **Supabase Inc**. *Database Security and Row-Level Security in Supabase*. [https://supabase.com/docs/guides/auth/row-level-security](https://supabase.com/docs/guides/auth/row-level-security)
4.  **Expo Team**. *Expo Application Framework Documentation for React Native*. [https://docs.expo.dev/](https://docs.expo.dev/)
5.  **Commission Nationale de contrôle de la protection des Données à caractère Personnel (CNDP)**. *Loi n° 09-08 relative à la protection des personnes physiques à l'égard du traitement des données à caractère personnel*. [https://www.cndp.ma/](https://www.cndp.ma/)
6.  **OpenAI API Documentation**. *Prompt Engineering Guide and System Prompts*. [https://platform.openai.com/docs/guides/prompt-engineering](https://platform.openai.com/docs/guides/prompt-engineering)
