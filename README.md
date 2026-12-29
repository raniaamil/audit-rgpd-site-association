# Audit RGPD d'un site d'association (cas réel, données anonymisées)

Cas réel : site de l'association Maison d'Actions Solidaires, audité avec l'accord de sa présidente.

Projet de portfolio GRC : audit de conformité RGPD d'un site web d'association réel (Next.js, Supabase, Vercel), mené de bout en bout : inventaire, registre, écarts, plan d'action, corrections en production, contrat de sous-traitance, gestion d'incidents.

> **Transparence :** j'ai développé ce site moi-même, puis je l'ai audité comme si je ne l'avais pas écrit. Je n'ai donc pas d'indépendance vis-à-vis du périmètre ; la valeur du projet est dans la méthode, reproductible sur un autre site. Ce dépôt ne contient **aucune donnée personnelle réelle** : le nom de l'association est cité avec l'accord de sa présidente, et les données personnelles (membres, utilisateurs) sont anonymisées.

## Ce que contient le dépôt

| Fichier | Contenu |
|---|---|
| `01-registre-des-traitements.md` | Registre des traitements (art. 30) : 7 traitements, bases légales, durées, sous-traitants, transferts |
| `02-plan-d-action.md` | 34 constats classés par gravité, avec correction et statut (fait, à faire, écart accepté et justifié) |
| `03-registre-des-incidents.md` | Deux incidents de sécurité : faits, période, données, personnes, évaluation du risque (art. 33), limites |
| `04-addendum-article-28.md` | Contrat de sous-traitance entre l'association et le développeur, avec clause sur le code source |
| `05-procedure-violation.md` | Procédure de gestion des violations en six étapes, grille de risque, modèle de message |
| `06-textes-d-information.md` | Politique de confidentialité et textes d'information (art. 13) |

## Méthode en bref

1. **Inventaire** du code, du schéma de base et des services (hébergeur, base, e-mails).
2. **Registre** des traitements, avec les écarts constatés et ce qui relève d'une hypothèse (marqué ⚠).
3. **Plan d'action** : gravité, correction, statut. Certains écarts sont **acceptés** avec leur justification (décision de l'association).
4. **Corrections** déployées en production, **puis vérifiées en production** (pas seulement en local).
5. **Incidents** : constat, mesure de l'exposition, vérification d'exploitation, évaluation de l'article 33, décision laissée au responsable de traitement.
6. **Contrat** (art. 28) et **procédure** de violation.

## Résultats chiffrés

- 7 traitements documentés, 34 points au plan d'action.
- 2 incidents consignés : exposition établie sur environ 12 mois, **exploitation non établie** (aucun journal d'accès sur la période).
- 5 comptes administrateur vérifiés un par un avec l'association.
- Purge automatique des messages de contact à 12 mois, colonnes IP supprimées, secrets durcis, suite de 70 tests.

## Limites (honnêtes)

- Pas d'indépendance (voir plus haut).
- Pas de journaux d'accès sur la période d'exposition : on ne peut prouver ni l'exploitation ni son absence, seulement la vérification des comptes existants.
- Les décisions de notification (CNIL, personnes) appartiennent à l'association ; ce dépôt documente l'évaluation, pas la décision.
- Les bases légales et les délais retenus ont été validés par l'association. Un ⚠ marque un choix retenu avec l'association (hypothèse initiale).

## Suite du portfolio

Analyse de risques EBIOS RM (cas fictif), mini-SMSI ISO 27001, conformité IA, analyse d'écarts DORA.
