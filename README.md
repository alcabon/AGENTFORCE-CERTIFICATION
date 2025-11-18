# AGENTFORCE-CERTIFICATION

# Plan de Formation : Salesforce Certified Agentforce Specialist

## 📋 Vue d'ensemble de la certification

### Informations générales
- **Durée de l'examen** : 105 minutes
- **Nombre de questions** : 60 questions à choix multiples/sélection multiple
- **Score de réussite** : 73%
- **Coût** : Gratuit jusqu'au 31 décembre 2025 (retake à 100$)
- **Format** : En ligne ou centre de test
- **Prérequis** : Aucun (mais connaissance de Salesforce recommandée)

### Répartition des domaines d'examen

| Domaine | Pondération | Contenu principal |
|---------|-------------|-------------------|
| **Prompt Engineering** | 30% | Prompt Builder, templates, grounding |
| **Concepts Agentforce** | 30% | Agents, reasoning engine, topics, actions |
| **Agentforce & Data Cloud** | 20% | Data Library, retrievers, intégration |
| **Agentforce & Service Cloud** | 10% | Service Agent, cas d'usage client |
| **Agentforce & Sales Cloud** | 10% | SDR Agent, Sales Coach |

---

## 🎯 Plan de formation sur 8 semaines (10-15h/semaine)

### **SEMAINE 1-2 : Fondations et Prompt Engineering (30%)**

#### Objectifs d'apprentissage
- Comprendre les bases de l'IA générative et d'Agentforce
- Maîtriser Prompt Builder
- Apprendre les techniques de grounding
- Gérer les templates de prompts

#### 📚 Ressources Trailhead
1. **Introduction to Agentforce** (Module)
   - Durée : 1h15
   - URL : `trailhead.salesforce.com/content/learn/modules/introduction-to-agentforce`

2. **Understanding Agentforce: AI Solutions for Business** (Module)
   - Durée : 45 min
   - Focus : Fonctionnalités et types d'agents

3. **Get Ready for Agentforce** (Trail)
   - Durée : 3h30
   - Focus : Stratégie AI et planification de projet

4. **Prompt Engineering pour Agentforce**
   - Étudier les cas d'usage de Prompt Builder
   - Comprendre field generation et flex types
   - Apprendre les meilleures pratiques

#### 🔨 Exercices pratiques
- [ ] Créer 5 templates de prompts différents
- [ ] Tester différentes techniques de grounding
- [ ] Identifier les rôles utilisateurs pour gérer les prompts
- [ ] Créer un prompt avec field generation

#### 📖 Concepts clés à maîtriser
- Quand utiliser Prompt Builder vs autres outils
- Rôles utilisateurs et permissions pour prompts
- Process de création et activation de templates
- Grounding techniques (Knowledge, CRM data, external data)
- Best practices pour des prompts efficaces

---

### **SEMAINE 3-4 : Concepts Agentforce (30%)**

#### Objectifs d'apprentissage
- Comprendre le reasoning engine
- Maîtriser la configuration des agents
- Apprendre topics, actions et filtres
- Gérer la sécurité Agentforce

#### 📚 Ressources Trailhead
1. **Quick Start: Build Your First Agent with Agentforce** (Project)
   - Durée : 1h30
   - Hands-on : Construction complète d'un agent

2. **Explore Agentforce: Your Guide to Autonomous Agents** (Module)
   - Durée : 1h
   - Focus : Architecture et composants

3. **Agentforce Concepts - Cert Prep Module**
   - URL : Module de préparation spécifique certification

4. **Agent Builder Deep Dive**
   - Configuration avancée
   - Topics personnalisés vs standard

#### 🔨 Exercices pratiques
- [ ] Créer un Employee Agent personnalisé
- [ ] Configurer des standard topics et custom topics
- [ ] Créer 3 custom actions (Apex, Flow, Prompt Template)
- [ ] Tester le comportement déterministe avec filtres et variables
- [ ] Configurer les permissions Agent User
- [ ] Déployer un agent du sandbox vers production

#### 📖 Concepts clés à maîtriser
- **Reasoning Engine** : Comment il interprète et répond
- **Types d'agents** : Employee, Service, Sales - quand utiliser chacun
- **Topics** : Standard vs custom, configuration
- **Actions** : Standard vs custom (Apex, Flow, Prompt Template, API)
- **Agent User** : Concept et application par type d'agent
- **Filtres et variables** : Gérer le comportement déterministe
- **Testing Center** : Tests et validation
- **Déploiement** : Sandbox vers production
- **Canaux** : Digital experience, email, Slack

---

### **SEMAINE 5 : Agentforce & Data Cloud (20%)**

#### Objectifs d'apprentissage
- Comprendre Data Cloud integration
- Maîtriser Agentforce Data Library
- Utiliser les retrievers efficacement
- Techniques avancées (chunking, indexing, hybrid search)

#### 📚 Ressources Trailhead
1. **Data Cloud Basics** (Module)
   - Durée : 2h
   - Focus : Architecture et intégration

2. **Agentforce Data Library Deep Dive**
   - Configuration et utilisation
   - Best practices

3. **Grounding Techniques with Data Cloud**
   - Retrievers configuration
   - Chunking et indexing strategies

#### 🔨 Exercices pratiques
- [ ] Configurer Data Cloud pour un agent
- [ ] Créer un Data Library avec plusieurs sources
- [ ] Configurer un retriever pour grounding
- [ ] Implémenter hybrid search
- [ ] Tester la précision des réponses avec/sans Data Library
- [ ] Créer un agent utilisant structured et unstructured data

#### 📖 Concepts clés à maîtriser
- **Data Library** : But et configuration
- **Retrievers** : Comment ils améliorent les réponses
- **Grounding** : Données structurées vs non structurées
- **Chunking** : Techniques de découpage de données
- **Indexing** : Optimisation de la recherche
- **Hybrid Search** : Combinaison de méthodes de recherche
- **Data sources** : CRM, Knowledge, external data via Data 360

---

### **SEMAINE 6 : Agentforce for Service Cloud (10%)**

#### Objectifs d'apprentissage
- Configurer Service Agent
- Intégrer avec Knowledge articles
- Gérer escalades et handoffs
- Cas d'usage spécifiques Service

#### 📚 Ressources Trailhead
1. **Explore Agentforce for Service** (Module)
   - Durée : 1h15
   - Focus : Configuration et déploiement

2. **Quick Start: Build a Service Agent** (Project)
   - Durée : 1h30
   - Hands-on complet

3. **Service Cloud Einstein Features**
   - Generative AI dans Service Cloud

#### 🔨 Exercices pratiques
- [ ] Créer un Service Agent pour support client
- [ ] Intégrer avec Knowledge articles
- [ ] Configurer des canaux (web, email)
- [ ] Tester l'escalation vers agents humains
- [ ] Configurer des réponses 24/7
- [ ] Personnaliser le ton et la voix de l'agent

#### 📖 Concepts clés à maîtriser
- **Service Agent capabilities** : Réponses automatiques, deflection
- **Knowledge integration** : Grounding avec articles
- **Escalation workflows** : Quand et comment transférer
- **Channels** : Self-service portals, messaging
- **Case management** : Création et gestion automatique
- **Generative AI features** : Spécifiques à Service Cloud

---

### **SEMAINE 7 : Agentforce for Sales Cloud (10%)**

#### Objectifs d'apprentissage
- Comprendre SDR Agent et Sales Coach
- Configurer agents pour Sales
- Intégrer avec le cycle de vente
- Lead nurturing automatique

#### 📚 Ressources Trailhead
1. **Agentforce for Sales**
   - SDR Agent configuration
   - Sales Coach setup

2. **Einstein for Sales Features**
   - AI dans Sales Cloud

3. **Sales Development Best Practices**
   - Lead qualification
   - Meeting scheduling

#### 🔨 Exercices pratiques
- [ ] Configurer un SDR Agent pour lead nurturing
- [ ] Créer un Sales Coach pour role-play
- [ ] Intégrer avec CRM data (leads, opportunities)
- [ ] Configurer réponses aux objections
- [ ] Tester meeting scheduling automatique
- [ ] Créer des action plans personnalisés

#### 📖 Concepts clés à maîtriser
- **SDR Agent** : Top of funnel, lead nurturing
- **Sales Coach** : Bottom of funnel, deal coaching
- **Use cases** : Quand utiliser chaque type d'agent
- **CRM integration** : Leads, contacts, opportunities
- **Role-playing** : Configuration et personnalisation
- **Automation** : Qualification, scheduling, follow-ups
- **Generative AI features** : Spécifiques à Sales Cloud

---

### **SEMAINE 8 : Révision intensive et préparation finale**

#### Objectifs
- Consolider toutes les connaissances
- Pratiquer avec questions d'examen
- Réviser les points faibles
- Stratégie d'examen

#### 📚 Activités
1. **Révision par domaine**
   - Jour 1-2 : Prompt Engineering (30%)
   - Jour 3-4 : Concepts Agentforce (30%)
   - Jour 5 : Data Cloud (20%)
   - Jour 6 : Service & Sales (20%)

2. **Practice Exams**
   - FocusOnForce Practice Exam (recommandé)
   - Trailhead Challenge questions
   - Community practice questions

3. **Flashcards**
   - Créer flashcards pour concepts clés
   - Réviser définitions et use cases
   - Pratiquer reconnaissance de scénarios

4. **Hands-on Final**
   - Construire un agent complet de A à Z
   - Intégrer tous les composants appris
   - Tester et déployer

#### 🎯 Checklist finale
- [ ] Revoir tous les modules Trailhead complétés
- [ ] Compléter au moins 2 practice exams complets
- [ ] Score > 80% sur practice exams
- [ ] Réviser les erreurs des practice exams
- [ ] Relire le guide d'examen officiel
- [ ] Vérifier les updates récentes (Summer '25)
- [ ] Préparer environnement d'examen
- [ ] Planifier pause mentale avant examen

---

## 📚 Ressources complémentaires

### Documentation officielle
- **Salesforce Help** : Agentforce documentation
- **Exam Guide** : Guide officiel de l'examen
- **Release Notes** : Dernières mises à jour
- **Agentforce Developer Guide**

### Communautés
- **Trailblazer Community** : Forums et discussions
- **Agentblazer Community (Slack)** : Support communautaire
- **LinkedIn Learning Groups** : Groupes d'étude
- **Reddit r/salesforce** : Questions et discussions

### Outils d'étude
- **FocusOnForce Study Guide** : Guide détaillé + practice exams (payant)
- **Trailhead Modules** : Gratuit et officiel
- **YouTube** : Tutoriels et walkthroughs
- **Blogs Salesforce** : SalesforceBen, Apex Hours

### Practice Exams recommandés
1. **FocusOnForce** (le plus complet)
2. **ExamTopics** (questions communautaires)
3. **Trailhead Practice Questions**
4. **Udemy Practice Tests**

---

## 🏆 Programme Agentblazer Status

### Les 3 niveaux
1. **Champion** (Fondations)
   - Comprendre concepts de base
   - 1ère expérience hands-on
   - Durée : 2-3 semaines

2. **Innovator** (Application)
   - Implémenter solutions Agentforce
   - Use cases business réels
   - Durée : 3-4 semaines

3. **Legend** (Expert)
   - Stratégies complexes
   - Gestion du lifecycle complet
   - Préparation certification
   - Durée : 2-3 semaines

**Important** : Suivre le programme Agentblazer vous prépare naturellement à la certification tout en gagnant des badges et de la reconnaissance.

---

## 💡 Conseils pour réussir l'examen

### Pendant la préparation
1. **Hands-on is KEY** : Pratiquez dans un environnement Salesforce
2. **Scénarios réels** : Pensez en termes de cas d'usage business
3. **Documentation** : Lisez la doc officielle, pas seulement Trailhead
4. **Communauté** : Posez questions sur Slack Agentblazer
5. **Régularité** : 1-2h par jour vaut mieux que 10h le weekend

### Structure des questions
- **1 réponse correcte** : La meilleure pratique
- **1 réponse incorrecte** : Clairement fausse
- **1 réponse piège** : Semble correcte mais n'est pas la best practice

### Le jour de l'examen
1. **Gestion du temps** : 105 min / 60 questions = 1min45/question
2. **Lisez bien** : "select ALL that apply" vs "select ONE"
3. **Élimination** : Éliminez les réponses évidemment fausses
4. **Marquer pour révision** : Si incertain, marquez et continuez
5. **Scenarios** : Identifiez le problème avant de choisir la solution
6. **Mots-clés** : "best practice", "most efficient", "recommended"

### Après chaque practice exam
- Noter score par domaine
- Identifier patterns d'erreurs
- Réviser concepts mal compris
- Refaire questions ratées
- Objectif : progresser de 5-10% à chaque test

---

## 📊 Suivi de progression

### Tableau de bord personnel

| Domaine | Pondération | Trailhead ✓ | Practice Score | Status |
|---------|-------------|-------------|----------------|--------|
| Prompt Engineering | 30% | ⬜ | _/100 | 🔴 |
| Concepts Agentforce | 30% | ⬜ | _/100 | 🔴 |
| Data Cloud | 20% | ⬜ | _/100 | 🔴 |
| Service Cloud | 10% | ⬜ | _/100 | 🔴 |
| Sales Cloud | 10% | ⬜ | _/100 | 🔴 |
| **TOTAL** | **100%** | **0/25** | **_/100** | 🔴 |

**Légende** : 
- 🔴 < 70% : Besoin de travail
- 🟡 70-85% : Presque prêt
- 🟢 > 85% : Prêt pour l'examen

### Badges Trailhead à obtenir (minimum)
- [ ] Introduction to Agentforce
- [ ] Explore Agentforce
- [ ] Quick Start: Build Your First Agent
- [ ] Agentforce for Service
- [ ] Cert Prep: Agentforce Specialist
- [ ] Champion Agentblazer Status
- [ ] Innovator Agentblazer Status
- [ ] Legend Agentblazer Status (recommandé)

---

## 🚀 Checklist avant inscription

- [ ] Complété au minimum 15 modules Trailhead
- [ ] Construit au moins 3 agents différents
- [ ] Score > 80% sur 2 practice exams consécutifs
- [ ] Révision complète des 5 domaines
- [ ] Compréhension des updates Summer '25
- [ ] Environnement d'examen testé (si online)
- [ ] Planning de révision J-1 établi
- [ ] Confiance et état d'esprit positif ✓

---

## 📅 Calendrier suggéré de 8 semaines

| Semaine | Focus | Heures/semaine | Objectif |
|---------|-------|----------------|----------|
| S1 | Fondations + Prompt Engineering (1/2) | 12h | Comprendre bases |
| S2 | Prompt Engineering (2/2) | 10h | Maîtriser prompts |
| S3 | Concepts Agentforce (1/2) | 15h | Agents et reasoning |
| S4 | Concepts Agentforce (2/2) | 15h | Configuration avancée |
| S5 | Data Cloud | 12h | Intégration données |
| S6 | Service Cloud | 8h | Cas d'usage service |
| S7 | Sales Cloud + Révision | 10h | Compléter domaines |
| S8 | Révision intensive + Exam | 12h | Prêt pour certification |

**Total : 94 heures** (moyenne 12h/semaine)

---

## 🎓 Après la certification

### Maintenir la certification
- **Maintenance Module** : Summer '25 à compléter avant août 2025
- **Nouveaux modules** : Chaque release (3x/an)
- **Veille technologique** : Suivre les updates Agentforce

### Progresser
- **Certifications avancées** : Platform Developer, Architect
- **Spécialisations** : Data Cloud Consultant
- **Communauté** : Partager connaissances, mentorer

### Opportunités carrière
- Agentforce Specialist
- AI Solutions Architect
- Salesforce Consultant AI
- Agentforce Implementation Lead

---

## 📞 Support et aide

### En cas de blocage
1. **Trailblazer Community** : Poser des questions
2. **Slack Agentblazer** : Support en temps réel
3. **Office Hours** : Sessions avec experts Salesforce
4. **Trailhead Help** : Support officiel

### Contact Salesforce
- Support certification : certification@salesforce.com
- Problème technique examen : Contacter Webassessor
- Questions produit : Trailhead Help Center

---

## ✅ Synthèse : Réussir en 3 étapes

### 1. APPRENDRE (Semaines 1-7)
- Compléter tous les modules Trailhead
- Pratiquer dans un org Salesforce
- Construire des agents réels
- Atteindre Legend Agentblazer Status

### 2. PRATIQUER (Semaine 8)
- 2-3 practice exams complets
- Réviser erreurs et lacunes
- Flashcards concepts clés
- Scénarios et use cases

### 3. RÉUSSIR (Jour de l'examen)
- Bien dormir la veille
- Environnement calme
- Gérer temps (1m45/question)
- Confiance en préparation

---

**Bonne chance pour votre certification Salesforce Agentforce Specialist !** 🚀

*Document créé le : Novembre 2025*
*Version : 1.0*
*Dernière mise à jour : Aligné sur Summer '25 release*
