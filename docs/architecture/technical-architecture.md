# Architecture technique du socle V1

## Autorité et périmètre

Cette architecture applique la
[direction produit V1](../product/nvbes-product-strategy.md) et
l'[ADR 0013](../adr/0013-modular-monolith-api-and-unified-worker.md). Elle
décrit le socle actif : Identity, Account et la livraison Email. Billing,
Trust/Risk, Region, Platform et Consent sont archivés sous `archive/` et ne
sont plus compilés. Cloud/Drive, le stockage de fichiers et les consoles
Enterprise sont hors V1.

## Principes

- frontières de domaine strictes, même lorsque l'infrastructure est mutualisée ;
- aucune dépendance vers un produit final ;
- coût, sécurité, restauration et exploitation manuelle traités dès la
  conception ;
- scale-to-zero et capacité maximale bornée ;
- configuration fail-closed : hors `development`/`test`, aucun secret n'est
  généré et une variable absente empêche le démarrage ;
- automatisation ajoutée uniquement après un besoin mesuré ;
- aucune dette structurelle connue dans le périmètre livré.

## Stack

- API serverless Axum (`apps/api`) et worker unique (`apps/worker`) ;
- PostgreSQL 17 comme stockage transactionnel unique, un schéma par domaine
  (`identity`, `account`), chacun avec sa propre table de migrations ;
- vérification des jetons in-process : Account reçoit un `ActivityVerifier`
  (SDK Identity) implémenté sur `TokenService::introspect`, sans appel HTTP ;
- emails rendus et envoyés dans le worker (`DirectEmailDelivery` : SMTP ou
  Scaleway TEM) ;
- TypeScript, React 19, Vite+, TanStack Router et shadcn/ui pour
  `identity-web` et `account-web` ;
- OpenAPI 3.0 (`utoipa`) pour les contrats d'API synchrones ;
- Cloudflare pour DNS, TLS, WAF et hébergement statique (Pages) ;
- Scaleway pour compute (Serverless Containers et Jobs), PostgreSQL et email
  (TEM) ;
- OpenTelemetry, Grafana Cloud et Sentry dans les paliers gratuits disponibles.

Redis, Kafka, ClickHouse, Kubernetes, broker, moteur de workflow et stockage
produit ne sont pas des dépendances V1. Ils exigent un besoin et un budget
démontrés.

## Bounded contexts

### Identity

Possède authentification, credentials, OAuth 2.0/OIDC (Authorization Code +
PKCE), sessions, MFA (TOTP, WebAuthn), récupération de mot de passe, DPoP et
notifications de sécurité. Une session présentée depuis un autre environnement
(famille de navigateur, d'OS ou préfixe réseau) exige une nouvelle connexion.
Identity ne possède ni profil produit ni abonnement.

### Account

Possède profil, préférences, consentements légaux authentifiés et audités,
export RGPD et clôture de compte. Les équipes et l'autorisation Billing sont
retirées de la V1 ; les lignes d'équipe existantes restent exportées et
effacées lors d'une demande RGPD.

### Email

Bibliothèque (`libs/rust/email`) de commandes, gabarits et livraison. Le
worker l'exécute en process ; l'ancien service gRPC est archivé.

## Topologie V1

```mermaid
flowchart TD
    subgraph Clients["Clients"]
        U["Navigateurs et outils OSS"]
        WebIdentity["identity-web (Cloudflare Pages)"]
        WebAccount["account-web (Cloudflare Pages)"]
    end

    CF["Cloudflare (DNS, TLS, WAF)"]

    subgraph Scaleway["Scaleway Serverless"]
        subgraph API["apps/api (Serverless Container, min_scale = 0)"]
            Router["Axum Router"]
            IdentityDomain["Domaine Identity"]
            AccountDomain["Domaine Account"]
        end

        subgraph Worker["apps/worker"]
            Serve["serve (Container) : identity-emails, privacy-retention"]
            Run["run task (Job) : migrate, rotate-mfa-key"]
        end
    end

    DB[("PostgreSQL 17 : schémas identity, account")]
    TEM["Scaleway TEM ou SMTP"]

    U --> CF
    WebIdentity --> CF
    WebAccount --> CF
    CF --> Router
    Router --> IdentityDomain
    Router --> AccountDomain
    AccountDomain -->|"ActivityVerifier in-process"| IdentityDomain
    API -->|SQLx| DB
    Serve -->|SQLx| DB
    Run -->|SQLx| DB
    Serve --> TEM
```

- **API (`apps/api`)** : un seul conteneur HTTP, écoute sur `$PORT`, aucune
  tâche de fond et aucune migration ; pool SQLx `min_connections = 0`.
- **Worker (`apps/worker`)** : `serve` boucle sur les tâches récurrentes listées
  dans `NVBES_WORKER_TASKS` ; `run <task>` exécute un lot pour un Scaleway Job
  et sort en erreur en cas d'échec. Les migrations passent par
  `run migrate` avant chaque déploiement.
- **Secrets partagés** : `NVBES_IDENTITY_MFA_ENCRYPTION_KEY` et
  `NVBES_IDENTITY_RATE_LIMIT_KEY` sont identiques sur l'API et le worker.
- **CORS** : aucune couche globale ; Identity autorise les origines des clients
  enregistrés, Account ses origines navigateur configurées.
- **IP client** : seuls les pairs de `NVBES_TRUSTED_PROXY_CIDRS` peuvent fournir
  `X-Forwarded-For` ; le saut non approuvé le plus proche fait foi.
- staging et previews sont éphémères.

## Capacités partagées

Restent des bibliothèques, modules ou contrats tant qu'une extraction n'est pas
justifiée :

- audit append-only ;
- idempotence, jobs bornés et retries ;
- propagation des identifiants de corrélation ;
- erreurs, traces et métriques ;
- quotas, unités de coût et budget FinOps ;
- feature flags et kill switches ;
- rate limiting ;
- commandes et gabarits d'email ;
- SDK générés depuis les contrats.

Une capacité devient un service seulement si des mesures démontrent un cycle de
vie de données autonome, un déploiement ou une disponibilité indépendants,
plusieurs consommateurs réseau stables ou une contention réelle.

## Communications

Les domaines communiquent in-process par traits Rust, sans appel réseau
interne. Les appels sortants (fournisseur email) ont un timeout explicite ; un
timeout ne vaut jamais succès.

Le travail asynchrone repose sur des files PostgreSQL consommées par le worker
(`identity-emails`, `privacy-retention`). Aucun broker permanent n'est ajouté
sans volume ou isolation mesuré.

## Administration et sécurité

- le premier opérateur reçoit `platform_owner`, jamais une permission codée sur
  un email ;
- lecture et action sont séparées ;
- MFA et step-up protègent les commandes sensibles ;
- les données personnelles sont masquées par défaut ;
- chaque commande sensible exige motif et clé d'idempotence ;
- une action destructive est différée et annulable lorsqu'elle peut l'être ;
- les demandes rares sont traitées manuellement et auditées.

Les rôles futurs de support, risque et sécurité restent distincts dans le
modèle, même s'ils ne sont pas attribués en V1.

## FinOps et modes dégradés

Le contrat versionné fixe une cible à 20 EUR TTC et une limite absolue à 30 EUR
TTC par mois. Chaque domaine déclare coût fixe, unité marginale, quotas,
prévision à 30 jours, traitements essentiels et mode économique dégradé.

- 25 EUR : désactiver les traitements non essentiels ;
- 28 EUR : geler la création de nouvelles charges ;
- 30 EUR : conserver uniquement les parcours essentiels à l'intégrité des
  comptes existants.

Les factures et estimations TTC vérifiées manuellement sont l'autorité jusqu'à
la livraison d'une collecte automatique réellement fiable et gratuite.

## Résilience et données

- migrations versionnées, appliquées uniquement par `nvbes-worker run migrate` ;
- sauvegardes chiffrées et restauration démontrée ;
- RPO initial inférieur ou égal à 24 heures ;
- RTO initial inférieur ou égal à 8 heures ;
- logs, audits et analytics séparés ;
- secrets limités au service concerné ;
- aucune télémétrie ne bloque un parcours utilisateur.

Ces objectifs supposent une intervention manuelle et ne constituent pas un SLA.

## Gate d'extraction d'un produit

Le socle est validé lorsqu'un compte synthétique traverse Identity et Account
(inscription, Authorization Code + PKCE, consentement, profil), que le worker
livre et trace ses emails, qu'un export et une clôture RGPD aboutissent, que la
restauration est démontrée et que les coûts restent sous les deux gates.

La connexion du premier produit nécessite ensuite une conception séparée.
