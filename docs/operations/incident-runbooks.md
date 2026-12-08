# Runbooks incidents — socle V1

## Statut et périmètre

Ces runbooks s'appliquent au socle actif : l'API (Identity et Account) et le
worker unique (emails, rétention RGPD, migrations). Billing et Trust/Risk sont
archivés. Les sections Object Storage, bucket public, upload/download et beta
Drive sont conservées pour un futur produit et ne constituent pas des
prérequis V1 actifs.

Un seul opérateur assure actuellement la réponse. Les actions sont manuelles,
motivées et auditées ; une automatisation n'est ajoutée qu'après besoin mesuré
et preuve de compatibilité avec le budget global. Voir la
[direction produit](../product/nvbes-product-strategy.md).

## Cadre

Severites:

- `SEV1`: fuite de donnees, bucket public, corruption/perte donnees, indisponibilite majeure.
- `SEV2`: parcours critique indisponible, migration staging cassee, emails de sécurité bloqués, worker RGPD bloque.
- `SEV3`: degradation limitee, alerte non critique, bug avec contournement.

Pour chaque incident:

1. Designer un incident owner.
2. Ouvrir un canal incident.
3. Noter heure de debut, impact, environnement, release courante, `request_id` si disponible.
4. Preserver logs et audit.
5. Contenir avant de corriger.
6. Documenter decision, mitigation, verification et postmortem si SEV1/SEV2.

## API Down

Signaux:

- `/health` en erreur ou timeout.
- hausse 5xx;
- alert `api-5xx-high`;
- smoke staging rouge.

Diagnostic:

```bash
curl -i "$NVBES_STAGING_API_BASE_URL/health"
curl -i "$NVBES_STAGING_API_BASE_URL/metrics"
```

Actions:

- Verifier dernier deploiement API.
- Verifier variables `NVBES_ENV`, `NVBES_DATABASE_URL`, `NVBES_API_PORT`.
- Verifier connectivite PostgreSQL.
- Redemarrer API si crashloop.
- Rollback binaire si incident post-release.

Validation:

- `/health` ok.
- `pnpm test:smoke:staging` vert.
- 5xx stabilises.

## PostgreSQL Down ou Saturation

Signaux:

- `/health` timeout;
- logs `database_error`;
- pool sature;
- alerte `postgres-saturation`.

Actions:

- Confirmer etat Scaleway Managed PostgreSQL.
- Verifier endpoint prive et firewall.
- Suspendre migrations en cours.
- Reduire trafic beta si saturation.
- Restaurer depuis backup uniquement avec validation privacy si corruption.

Validation:

- connexions API retablies;
- migrations non bloquees;
- `pnpm test:smoke:staging` vert.

## Object Storage Indisponible

Signaux:

- echecs upload/download;
- erreurs storage dans dashboard `uploads-downloads`;
- hausse tickets beta sur partage public.

Actions:

- Verifier statut Scaleway Object Storage.
- Verifier credentials runtime.
- Verifier CORS bucket et endpoint.
- Desactiver temporairement creation de liens publics si exposition non fiable.
- Ne jamais rendre le bucket public pour contourner l'incident.

Validation:

- upload session creee;
- download URL creee;
- lien public test repond sans 5xx.

## Bucket Public Suspect

Signaux:

- alert `public-bucket-suspected`;
- scan policy detecte ACL publique;
- acces direct non signe possible.

Severite: SEV1.

Actions immediates:

- Bloquer tout acces public bucket.
- Revoquer credentials suspects.
- Preserver logs object storage, Cloudflare et API.
- Identifier fenetre d'exposition.
- Ouvrir analyse violation donnees personnelles si contenu client potentiellement expose.

Validation:

- listing public impossible;
- objet direct impossible sans URL signee valide;
- nouvelles URLs signees courtes fonctionnent.

## Public API Network Risk

Signaux:

- alerte `nvbes-public-api-network-policy-blocks`;
- alerte `nvbes-public-api-high-geo-risk-ratio`;
- hausse de `drive_public_api_network_policy_blocks_total`;
- hausse du ratio `drive_public_api_high_risk_requests_total / drive_public_api_geo_requests_total`;
- logs/audit `network_risk_blocked` avec `network_block_reason`.

Severite: SEV2 si un workspace legitime est bloque, SEV3 si c'est un pic attendu de trafic hostile.

Actions:

- Identifier `reason`, `mode`, `workspace_id`, `request_id` et `geo_network_kind`.
- Verifier si la policy workspace est en `enforce`, `monitor_only` ou `disabled`.
- Comparer les labels `vpn`, `proxy`, `tor`, `datacenter` et le `geo_risk_score`.
- Contacter le workspace owner si le blocage touche un trafic legitime.
- Ajouter une allowlist CIDR expiree uniquement si l'origine est verifiee.
- Passer temporairement en `monitor_only` si un faux positif large bloque une integration critique.

Validation:

- le compteur de blocs se stabilise;
- les requetes legitimes repassent sans 403;
- les audits conservent `metadata.geo` et `network_block_reason`;
- l'allowlist temporaire a une date d'expiration.

## Worker Jobs

Signaux:

- `/health/ready` du worker en erreur, ou conteneur `serve` arrêté ;
- logs `worker task failed` répétés pour une même `task` ;
- Scaleway Job `run <task>` terminé avec un code de sortie non nul ;
- emails de sécurité ou de récupération non reçus.

Actions:

- Verifier le statut du conteneur worker, puis ses logs filtrés par `task`.
- Verifier `NVBES_WORKER_TASKS`, `DATABASE_URL` et que
  `NVBES_IDENTITY_MFA_ENCRYPTION_KEY` est identique à celle de l'API.
- Verifier PostgreSQL et le fournisseur email (Scaleway TEM ou SMTP) avant de
  redemarrer le worker.
- Identifier la cause du dernier echec avant toute relance.
- Rejouer un lot isolé avec `nvbes-worker run <task>` (Scaleway Job) ; la
  sortie JSON résume ce qui a été traité.

Validation:

- `/health/ready` répond 200 ;
- les logs `worker task completed` reprennent pour chaque tâche active ;
- la file d'emails ou de demandes RGPD en attente diminue jusqu'à zéro ;
- aucun doublon metier n'a ete cree.

## Jobs RGPD Bloques

Signaux:

- export ou clôture reste `pending` ou `processing` au-delà de son échéance ;
- échecs répétés de la tâche `privacy-retention`.

Actions:

- Inspecter `account.account_exports` et `account.account_closures`.
- Relancer `nvbes-worker run privacy-retention` en staging si le bug est
  transitoire.
- Corriger, puis relancer le lot ; la tâche reprend les demandes échues.
- Si deadline RGPD menacee, escalader security/privacy owner.

Validation:

- export `completed` (ou `expired`) et clôture `completed`, avec trace dans
  `account.account_audit_events`;

## Migration Staging Echouee

Signaux:

- `pnpm db:migrate:staging` echoue;
- API ne demarre plus apres migration;
- schema incoherent.

Actions:

- Stopper deploiement.
- Capturer erreur migration et version appliquee.
- Ne pas relancer a l'aveugle.
- Si aucune donnee beta critique: restaurer snapshot staging.
- Si donnees beta a conserver: preparer migration corrective forward-only.

Validation:

- `cargo run -p nvbes-cloud-service -- migrate` termine;
- API demarre;
- smoke staging vert.

## Sensitive Export

Signaux :

- alerte `nvbes-siem-sensitive-export` ;
- export privacy, finance ou audit inhabituel ;
- volume ou horaire incohérent avec le ticket approuvé.

Actions :

- confirmer l’acteur, le tenant, le step-up et la justification ;
- suspendre le téléchargement ou révoquer l’URL signée si l’action est suspecte ;
- préserver l’audit local et son dernier anchor externe ;
- révoquer la session et ouvrir SEV1 si l’autorisation n’est pas démontrée ;
- évaluer l’exposition RGPD sans copier le contenu dans le canal incident.

Validation :

- export légitime rapproché d’une demande, ou accès révoqué ;
- aucun autre tenant accessible ;
- audit et anchor vérifiés.

## Destructive Action

Signaux :

- alerte `nvbes-siem-destructive-action` ;
- suppression de compte, tenant, workspace, secret ou donnée protégée.

Actions :

- confirmer la double approbation, le step-up et la période de grâce ;
- arrêter les workers de purge si l’action est suspecte ;
- conserver les backups, WAL, journaux et anchors WORM ;
- révoquer le principal et ses sessions ;
- restaurer uniquement dans un environnement isolé avant décision de reprise.

Validation :

- périmètre exact établi ;
- aucune suppression cross-tenant ;
- restauration testée et preuves attachées au postmortem.

## Rollback Applicatif

Declencheurs:

- regression P0/P1 sur auth, upload, partage public, audit, billing ou privacy;
- smoke staging rouge apres deploiement;
- hausse 5xx persistante.

Actions:

- Revenir au dernier artefact API/web connu stable.
- Ne pas rollback DB destructivement.
- Si migration incompatible, appliquer correctif forward-only.
- Relancer smoke.

Validation:

- parcours critique retabli;
- logs sans nouvelle erreur critique;
- incident cloture avec cause et action preventive.
