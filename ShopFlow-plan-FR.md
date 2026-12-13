# Projet ShopFlow - Industrialisation d'une application Kubernetes

## 1. Objectif du projet

Construire un projet DevOps réaliste afin de maîtriser le déploiement, l'automatisation et l'exploitation d'une application sur Kubernetes.

L'objectif est de se mettre dans la situation d'un ingénieur DevOps / Platform Engineer en entreprise et de réaliser les différentes étapes d'industrialisation :

- Conteneurisation et déploiement d'applications.
- Création et maintenance de Helm Charts.
- Gestion de plusieurs environnements.
- Automatisation des déploiements avec une pipeline CI/CD.
- Mise en place d'une architecture GitOps.
- Sécurisation et supervision de l'application.
- Gestion des mises à jour, incidents et rollbacks.

Le résultat final devra être un projet GitHub présentable dans un portfolio professionnel.

## 2. Application utilisée

**Google Online Boutique (Microservices Demo)**

Application e-commerce open source développée par Google, composée de 11 microservices utilisant différentes technologies et communiquant entre eux.

Elle comprend notamment :

- Un frontend.
- Un catalogue de produits.
- Un service de panier.
- Un service de paiement.
- Un service de commandes.
- Un service de livraison.
- Plusieurs autres microservices.

L'intérêt est de travailler sur une application déjà existante plutôt que de développer une application métier.

Le travail portera principalement sur son infrastructure et son industrialisation.

Ressources :

- Repository : [https://github.com/GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo)
- Helm Chart officiel : [https://github.com/GoogleCloudPlatform/microservices-demo/tree/main/helm-chart](https://github.com/GoogleCloudPlatform/microservices-demo/tree/main/helm-chart)
- Manifestes Kubernetes : [https://github.com/GoogleCloudPlatform/microservices-demo/tree/main/kubernetes-manifests](https://github.com/GoogleCloudPlatform/microservices-demo/tree/main/kubernetes-manifests)

Le Helm Chart officiel servira de référence pour comprendre les bonnes pratiques. L'objectif sera ensuite de créer ses propres charts dans un dépôt séparé.

## 3. Stack technique

### Outils principaux — à installer dès le départ

| Outil | Utilisation |
| --- | --- |
| GitHub | Gestion du code et du dépôt |
| Git | Branches, commits et Pull Requests |
| Docker | Conteneurisation |
| Kubernetes | Orchestration des applications |
| Kind | Cluster Kubernetes local |
| kubectl | Administration du cluster |
| Helm | Packaging et déploiement des applications |

### Outils d'industrialisation — à intégrer progressivement

| Outil | Utilisation |
| --- | --- |
| GitLab CI/CD | Automatisation des tests et déploiements |
| Argo CD | GitOps et synchronisation Kubernetes |
| Trivy | Analyse de sécurité des images et configurations |
| Prometheus | Collecte des métriques |
| Grafana | Dashboards et visualisation |
| Vault | Gestion des secrets |
| Terraform | Automatisation de l'infrastructure Cloud |

Il n'est pas nécessaire de tout installer dès le début. Les outils seront ajoutés au fur et à mesure des besoins du projet.

## 4. Architecture générale

Le projet sera organisé autour de trois parties.

**Application**

- Google Online Boutique.
- Ses 11 microservices.
- Redis pour la gestion des paniers.

**Plateforme Kubernetes**

- Kind.
- Kubernetes.
- Helm Charts.
- Ingress.
- Namespaces.
- Configurations par environnement.

**Industrialisation**

- GitHub.
- GitLab CI/CD.
- Argo CD.
- Sécurité.
- Monitoring.
- Documentation et procédures d'exploitation.

L'objectif final est de pouvoir déployer et maintenir l'application de manière automatisée et reproductible.

## 5. Déroulement du projet

Le projet sera découpé en cinq grandes phases.

### Phase 1 — Préparer l'environnement et découvrir l'application

Objectif : disposer d'un environnement fonctionnel avant de commencer le travail sur Helm.

Tâches :

- Installer Docker, Kind, kubectl et Helm.
- Créer le cluster Kubernetes local.
- Récupérer le projet Google Online Boutique.
- Déployer l'application avec ses manifestes existants.
- Vérifier le fonctionnement des microservices.
- Analyser les ressources Kubernetes utilisées.

Livrable : une application fonctionnelle sur un cluster Kubernetes local et une première compréhension de son architecture.

### Phase 2 — Créer et standardiser les Helm Charts

Objectif : remplacer les manifestes Kubernetes classiques par des Helm Charts réutilisables.

Tâches :

- Créer un premier chart pour le frontend.
- Comprendre les templates Helm et les fichiers values.yaml.
- Rendre configurables les images, ports, replicas et ressources.
- Créer les templates communs.
- Utiliser les helpers (_helpers.tpl).
- Standardiser les Deployments, Services, probes et labels.
- Étendre progressivement les charts aux autres microservices.
- Gérer les dépendances, notamment Redis.

Livrable : des Helm Charts fonctionnels, réutilisables et standardisés.

### Phase 3 — Gérer les environnements et automatiser les déploiements

Objectif : permettre de déployer l'application dans plusieurs environnements sans modifier les templates.

Environnements visés :

- DEV
- QA
- STAGING
- PROD

Tâches :

- Créer les fichiers de valeurs propres à chaque environnement.
- Adapter les ressources et le nombre de replicas.
- Gérer les versions des images.
- Séparer les configurations des secrets.
- Construire une pipeline GitLab CI/CD.
- Automatiser les tests des charts.
- Automatiser la construction et la publication des images.
- Mettre en place Argo CD.
- Connecter Argo CD au dépôt Git.
- Automatiser les déploiements avec GitOps.

Livrable : une chaîne CI/CD et GitOps permettant de déployer et de promouvoir les applications entre les environnements.

### Phase 4 — Sécuriser et superviser la plateforme

Objectif : appliquer les bonnes pratiques de sécurité et disposer d'une visibilité sur l'état de l'application.

Tâches :

- Configurer les Security Contexts.
- Éviter l'exécution des conteneurs en root.
- Configurer les permissions RBAC.
- Mettre en place les NetworkPolicies.
- Gérer les secrets avec Vault ou une solution équivalente.
- Scanner les images et configurations avec Trivy.
- Installer Prometheus et Grafana.
- Configurer les métriques et les dashboards.
- Mettre en place des alertes.

Livrable : une plateforme sécurisée et supervisée.

### Phase 5 — Exploitation et maintenance

Objectif : savoir maintenir la plateforme et résoudre les problèmes rencontrés en production.

Tâches :

- Tester les mises à jour Helm.
- Gérer les versions des releases.
- Effectuer des rollbacks.
- Simuler des incidents Kubernetes.
- Diagnostiquer les problèmes de pods, services et déploiements.
- Corriger les erreurs de configuration.
- Tester les migrations.
- Rédiger les procédures d'exploitation.
- Documenter l'architecture et les opérations.

Exemples d'incidents à simuler :

- Pod en CrashLoopBackOff.
- ImagePullBackOff.
- Pod bloqué en Pending.
- Service inaccessible.
- Échec d'une mise à jour Helm.
- Application Argo CD OutOfSync.
- Rollback impossible.

Livrable : des procédures de maintenance, des runbooks et des scénarios de dépannage documentés.

## 6. Backlog des tâches

Les tâches seront suivies sous forme de tickets Jira ou GitHub Projects.

| ID | Tâche | Priorité |
| --- | --- | --- |
| SF-001 | Installer l'environnement Kubernetes local | Haute |
| SF-002 | Déployer l'application existante | Haute |
| SF-003 | Analyser les manifestes Kubernetes | Haute |
| SF-004 | Créer le premier Helm Chart frontend | Haute |
| SF-005 | Paramétrer les charts avec values.yaml | Haute |
| SF-006 | Gérer les différents environnements | Haute |
| SF-007 | Créer des charts réutilisables | Haute |
| SF-008 | Gérer les dépendances Helm | Moyenne |
| SF-009 | Automatiser les tests des charts | Haute |
| SF-010 | Construire le pipeline CI/CD | Haute |
| SF-011 | Déployer avec Argo CD | Haute |
| SF-012 | Sécuriser les déploiements | Moyenne |
| SF-013 | Installer le monitoring | Moyenne |
| SF-014 | Tester les upgrades et rollbacks | Haute |
| SF-015 | Documenter l'exploitation | Haute |

Chaque ticket devra contenir :

- Le contexte.
- L'objectif.
- Les tâches techniques.
- Les livrables attendus.
- Les critères d'acceptation.
- Les tests à effectuer.

## 7. Organisation du dépôt Git

Le dépôt principal sera organisé de la manière suivante :

```text
shopflow-platform/
│
├── application/
│   └── online-boutique/
│
├── helm-charts/
│   ├── frontend/
│   ├── cartservice/
│   ├── checkoutservice/
│   ├── paymentservice/
│   ├── productcatalogservice/
│   └── redis/
│
├── environments/
│   ├── dev/
│   ├── qa/
│   ├── staging/
│   └── production/
│
├── gitops/
│   ├── applications/
│   └── projects/
│
├── .gitlab/
│   └── ci/
│
├── security/
├── observability/
├── tests/
│
└── docs/
    ├── architecture.md
    ├── deployment.md
    ├── rollback.md
    └── runbooks/
```

## 8. Résultat attendu

À la fin du projet, je dois être capable de démontrer que je sais :

- Déployer une application distribuée sur Kubernetes.
- Créer et maintenir des Helm Charts.
- Standardiser les déploiements de plusieurs microservices.
- Gérer plusieurs environnements.
- Automatiser les tests et déploiements.
- Utiliser Argo CD et GitOps.
- Sécuriser les déploiements.
- Superviser une application avec Prometheus et Grafana.
- Gérer les mises à jour et les rollbacks.
- Diagnostiquer et résoudre des incidents.
- Documenter une infrastructure et ses procédures d'exploitation.

Le dépôt GitHub devra contenir les charts, les pipelines, les configurations, les tests et la documentation permettant de présenter le projet lors d'un entretien DevOps, SRE ou Platform Engineer.

## 9. Méthode de travail

Le projet sera réalisé progressivement, comme dans une entreprise.

Pour chaque ticket :

1. Comprendre le besoin et le contexte.
2. Identifier les actions techniques nécessaires.
3. Réaliser le travail dans son environnement.
4. Tester le résultat.
5. Versionner le travail avec Git.
6. Documenter les éléments importants.
7. Faire une revue technique avant de passer au ticket suivant.

L'objectif est de travailler avec une logique professionnelle : comprendre, réaliser, tester, livrer et maintenir.

## 10. Première étape

Commencer par le ticket **SF-001 : Installer l'environnement Kubernetes local**.

Environnement recommandé :

- Docker.
- Kind.
- kubectl.
- Helm.
- GitHub.

Ensuite, passer au déploiement de Google Online Boutique avant de commencer la création des Helm Charts.

**Principe important : ne pas chercher à tout construire immédiatement. Chaque étape doit fonctionner et être validée avant de passer à la suivante.**
