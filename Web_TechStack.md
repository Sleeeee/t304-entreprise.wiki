## Architecture Globale

```
┌─────────────────┐         ┌──────────────────┐         ┌─────────────────┐
│  Frontend Web   │         │   Backend API    │         │   PostgreSQL    │
│  (React + Vite) │◄───────►│   (Laravel)      │◄───────►│  Self-hosted    │
│  + Inertia.js   │         │                  │         │                 │
└─────────────────┘         └──────────────────┘         └─────────────────┘
                                     │
                                     ▼
                            ┌──────────────────┐
                            │ Laravel Reverb   │
                            │  (WebSockets)    │
                            └──────────────────┘
```

---

## Backend

### **Laravel + PHP**

<img src="https://laravel.com/img/logomark.min.svg" height="80" alt="Laravel">

**Pourquoi ce choix ?**
- **Framework mature et complet** : Laravel offre une solution tout-en-un avec batteries included (auth, routing, ORM, queues, etc.)
- **Découverte technologique** : Largement utilisé en entreprise, excellente opportunité d'apprentissage d'un framework PHP moderne
- **Eloquent ORM** : ORM puissant et élégant pour gérer les relations complexes (utilisateurs, cours, progrès, exercices...)
- **Écosystème riche** : Packages de qualité pour toutes les fonctionnalités courantes
- **Documentation exceptionnelle** : Une des meilleures documentations du monde PHP
- **Laravel Reverb intégré** : Support natif des WebSockets pour les fonctionnalités temps réel

**Alternatives considérées :**
- **Symfony** : Plus verbeux et courbe d'apprentissage plus raide
- **NestJS** : Excellent mais on voulait découvrir l'écosystème PHP
- **Django** : Très bien mais moins de synergies avec React qu'Inertia.js

---

## Base de Données

### **PostgreSQL (Self-hosted)**

<img src="https://www.postgresql.org/media/img/about/press/elephant.png" height="80" alt="PostgreSQL">

**Pourquoi ce choix ?**
- **Robustesse éprouvée** : Base de données relationnelle de référence, parfaite pour des données structurées (utilisateurs, cours, exercices, progression)
- **Fonctionnalités avancées** : Support JSON, full-text search (recherche de vocabulaire), fenêtres analytiques (statistiques d'apprentissage)
- **Performance** : Excellente pour des requêtes complexes et des agrégations (scores, classements, analytics)
- **Types de données riches** : Arrays, JSONB pour stocker des données flexibles (réponses d'exercices, paramètres utilisateur)
- **Self-hosted** : Contrôle total sur les données, pas de coûts cachés, parfait pour un projet étudiant
- **Excellent support Laravel** : Intégration native avec migrations et Eloquent

**Alternatives considérées :**
- **MySQL** : Moins de fonctionnalités avancées que PostgreSQL
- **MongoDB** : NoSQL moins adapté à notre modèle relationnel (utilisateurs ↔ cours ↔ exercices ↔ progression)
- **Supabase** : Solution managed intéressante mais on voulait apprendre le self-hosting
- **SQLite** : Trop limité pour une application multi-utilisateurs

---

## Authentification

### **Laravel Breeze / Sanctum**

**Pourquoi ce choix ?**
- **Solution native Laravel** : Authentification intégrée, maintenue par l'équipe Laravel
- **Laravel Sanctum** : API token authentication parfait pour les SPA React
- **Sécurité robuste** : Gestion CSRF, protection des routes, rate limiting intégré
- **Starter kit Breeze** : Scaffolding complet avec Inertia.js ready
- **Session management** : Gestion des sessions multi-appareils out-of-the-box
- **Password reset & verification** : Fonctionnalités email incluses

**Alternatives considérées :**
- **NextAuth/Auth.js** : Nécessiterait Next.js au lieu de Vite
- **Passport** : Plus complexe que nécessaire pour notre cas d'usage
- **BetterAuth** : Moderne mais Laravel Sanctum est plus adapté à l'écosystème Laravel

---

## Frontend

### **React + Vite + Inertia.js**

<img src="https://img.icons8.com/color/48/vite.png" height="80" alt="Vite"> <img src="https://images.seeklogo.com/logo-png/27/2/react-logo-png_seeklogo-273845.png" height="80" alt="React">

**Pourquoi ce choix ?**
- **React** : Bibliothèque la plus utilisée en entreprise, compétence transférable
- **Vite** : Build tool ultra-rapide, HMR instantané, meilleure DX qu'avec Webpack
- **Inertia.js** : Pont élégant entre Laravel et React, permet de construire des SPA sans API REST complexe
- **Pas de duplication d'état** : Inertia évite la synchronisation frontend/backend, Laravel reste la source de vérité
- **Routing simplifié** : Utilise les routes Laravel directement
- **SSR possible** : Option d'ajouter le Server-Side Rendering plus tard si besoin

**Inertia.js - Le meilleur des deux mondes :**
- Expérience SPA moderne sans la complexité d'une API REST
- Partage automatique des données entre Laravel et React
- Type-safety possible avec TypeScript

**Alternatives considérées :**
- **Vue.js** : Excellente option mais React plus classique et plus demandé en entreprise
- **Angular** : Trop opinionné et verbeux pour notre projet
- **Svelte** : Intéressant mais écosystème moins mature
- **Next.js** : Nécessiterait une API REST séparée, plus de complexité

---

## UI & Styling

### **Tailwind CSS + shadcn/ui**

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d5/Tailwind_CSS_Logo.svg/1280px-Tailwind_CSS_Logo.svg.png" height="80" alt="Tailwind CSS">

**Pourquoi ce choix ?**
- **Tailwind CSS** : Utility-first CSS framework, développement rapide sans quitter le JSX
- **shadcn/ui** : Collection de composants React réutilisables, copiables et personnalisables
- **Pas de bundle JS supplémentaire** : shadcn copie les composants dans ton projet (vs bibliothèques lourdes)
- **Accessibilité** : Composants construits sur Radix UI, ARIA compliant par défaut
- **Personnalisation totale** : Tu possèdes le code des composants, facile à adapter
- **Design moderne** : Look professionnel out-of-the-box

**Composants shadcn utiles pour une app d'apprentissage :**
- **Dialog/Modal** : Pour les exercices interactifs
- **Progress** : Barres de progression d'apprentissage
- **Tabs** : Navigation entre leçons
- **Card** : Affichage de vocabulaire, exercices
- **Toast** : Notifications de succès/échec

**Alternatives considérées :**
- **Material UI** : Plus lourd, moins flexible
- **Chakra UI** : Excellent mais shadcn plus léger
- **CSS personnalisé** : Trop de temps de développement

---

## Temps Réel

### **Laravel Reverb (WebSockets)**

**Pourquoi ce choix ?**
- **Solution native Laravel** : Intégré depuis Laravel 11, pas de service externe nécessaire
- **WebSockets performants** : Communication bidirectionnelle pour les features temps réel
- **Broadcasting API Laravel** : Interface simple pour émettre des événements
- **Use cases pour l'apprentissage de langues** :
  - Notifications en temps réel (rappels de révision)
  - Challenges multi-joueurs
  - Leaderboards live
  - Système de streaks et gamification
  - Feedback instantané sur les exercices

**Alternatives considérées :**
- **Pusher** : Payant, dépendance externe
- **Polling HTTP** : Moins efficace, latence plus élevée
- **Server-Sent Events** : Communication unidirectionnelle uniquement

---

## Technologies Complémentaires

### **Gestion d'État Frontend**
- **Inertia.js props** : État géré côté serveur, pas besoin de Redux
- **React Hooks** : useState, useContext pour l'état local
- **Optionnel** : Zustand pour état global complexe si nécessaire

### **Validation**
- **Laravel Form Requests** : Validation côté serveur
- **Zod (optionnel)** : Validation TypeScript côté client

### **Développement**
- **Git/GitHub** : Contrôle de version et collaboration
- **ESLint + Prettier** : Qualité et cohérence du code
- **PHP CS Fixer** : Standards de code PHP
- **Composer** : Gestionnaire de dépendances PHP
- **npm/pnpm** : Gestionnaire de paquets JavaScript

---

## Cas d'Usage Spécifiques (SaaS d'Apprentissage)

### **Modèle de données typique**
```
Users (utilisateurs)
  ├── Subscriptions (abonnements)
  ├── Progress (progression par cours)
  ├── Achievements (badges, réalisations)
  └── Stats (statistiques d'apprentissage)

Courses (cours de langues)
  ├── Lessons (leçons)
  │   └── Exercises (exercices)
  │       └── UserAnswers (réponses utilisateurs)
  └── Vocabulary (vocabulaire)
```

### **Fonctionnalités typiques exploitant la stack**

1. **Système de révision espacée** (Spaced Repetition)
   - Laravel Queues pour planifier les révisions
   - PostgreSQL pour stocker les intervalles et scores
   - Notifications temps réel via Reverb

2. **Exercices interactifs**
   - React pour UI dynamique (drag & drop, QCM, écoute audio)
   - Inertia pour soumission et validation instantanée
   - Feedback immédiat depuis Laravel

3. **Progression et gamification**
   - PostgreSQL pour calculer les streaks et statistiques
   - shadcn Progress et Charts pour visualisation
   - Reverb pour updates live des leaderboards

4. **Gestion de contenu**
   - Laravel Nova (optionnel) pour backoffice admin
   - Upload d'audio/images pour exercices

---

## Justification Globale de la Stack

Cette stack a été choisie pour offrir :

1. **Apprentissage professionnel** : Technologies utilisées en entreprise (Laravel, React, PostgreSQL)
2. **Développement rapide** : Inertia.js évite la duplication backend/frontend
3. **Performance** : Vite pour le build, Laravel optimisé, PostgreSQL robuste
4. **Expérience utilisateur moderne** : SPA fluide avec React
5. **Scalabilité** : Architecture prête à grandir (queues, cache, réplication DB)
6. **Budget étudiant** : Stack entièrement gratuite et open source
7. **DX optimale** : HMR ultra-rapide, Eloquent élégant, composants shadcn prêts à l'emploi
8. **Fonctionnalités temps réel** : Reverb pour engagement utilisateur

---

## Ressources

- [[Laravel Documentation](https://laravel.com/docs)](https://laravel.com/docs)
- [[React Documentation](https://react.dev/)](https://react.dev)
- [[Inertia.js Documentation](https://inertiajs.com/)](https://inertiajs.com)
- [[Vite Documentation](https://vitejs.dev/)](https://vitejs.dev)
- [[PostgreSQL Documentation](https://www.postgresql.org/docs/)](https://www.postgresql.org/docs/)
- [[Tailwind CSS Documentation](https://tailwindcss.com/docs)](https://tailwindcss.com/docs)
- [[shadcn/ui Documentation](https://ui.shadcn.com/)](https://ui.shadcn.com)
- [[Laravel Reverb Documentation](https://laravel.com/docs/reverb)](https://laravel.com/docs/reverb)
- [[Laravel Sanctum Documentation](https://laravel.com/docs/sanctum)](https://laravel.com/docs/sanctum)

---

## Architecture Détaillée

### **Flow d'une requête Inertia**

```
1. User action (click button) 
   → 
2. Inertia request to Laravel route
   → 
3. Laravel Controller processes logic
   → 
4. Returns Inertia::render() with data
   → 
5. React component receives props
   → 
6. UI updates (no page reload)
```

### **Avantages de cette approche**
- ✅ Pas besoin d'API REST séparée
- ✅ Validation Laravel directement disponible
- ✅ Authentification unifiée
- ✅ Type-safety possible avec TypeScript + Ziggy (routes)
- ✅ SEO possible avec SSR
- ✅ Code partagé entre pages (layouts)

---