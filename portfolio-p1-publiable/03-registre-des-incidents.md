# Registre des incidents de sécurité (art. 33-5 RGPD) : brouillon

> Version anonymisée, publiable. Aucun nom, adresse e-mail ni identifiant réel.
> État : brouillon à relire et corriger. Je ne suis pas juriste : la qualification est à valider avec la fondatrice.

## INC-01 : Création de comptes administrateur sans authentification

| Champ | Contenu |
|---|---|
| Responsable de traitement | L'association (représentée par sa présidente) |
| Rédactrice | Rania (prestataire de développement, sous-traitant) |
| Date de la fiche | 18/11/2026 |

### 1. Constat
La route de création d'utilisateurs du back-office (`POST /api/users`) était joignable sans authentification et acceptait le rôle fourni dans la requête, avec « Administrateur » comme valeur par défaut. Aucune liste blanche de rôles n'existait. Le formulaire d'inscription public, lui, utilisait une autre route qui forçait le rôle « Utilisateur » : la faille n'était donc pas visible depuis l'interface, seulement par appel direct à l'API.

### 2. Période d'exposition
Du 10/08/2025 (création du site) au 15/08/2026 (premier déploiement en production contenant le correctif daté du 14/08/2026), soit environ 12 mois. Avant le 14/08/2025, il n'y avait aucun middleware ; ensuite, le middleware laissait volontairement passer la création sans jeton.

### 3. Données potentiellement concernées
Un administrateur non autorisé aurait eu accès aux données des comptes (prénom, nom, e-mail, photo, biographie), aux commentaires et aux messages du formulaire de contact. Les mots de passe sont stockés hachés.

### 4. Cause racine
Route de création conçue pour le back-office sans contrôle de l'appelant, sans liste blanche de rôles, avec un défaut permissif (principe du moindre privilège non appliqué).

### 5. Mesures correctives
- 14/08/2026 : contrôle d'accès ajouté sur la route.
- 18/11/2026 : liste blanche de rôles (Utilisateur, Rédacteur, Administrateur) côté API, contrainte `CHECK` en base, défaut en base passé à « Utilisateur ».
- 18/11/2026 : déploiement en production vérifié (la branche de production de l'hébergeur suivait une ancienne branche : corrigé).

### 6. Vérification d'exploitation
- Les 5 comptes Administrateur existants ont été listés (identifiant, prénom, initiale du nom, e-mail masqué, date de création).
- Chaque compte a été confirmé le 18/11/2026 par l'intermédiaire du prestataire comme appartenant à un bénévole de l'association, voulu comme tel.
- **Limites** : la base ne conserve ni l'auteur ni l'IP de création, et les journaux de l'hébergeur (offre gratuite) ne couvrent pas la période. L'absence d'abus ne peut donc être démontrée que par la vérification des comptes existants, pas par des journaux.

### 7. Évaluation (art. 33)
- Exposition possible pendant 12 mois : **établie**.
- Exploitation par un tiers : **non constatée** (aucun compte inconnu).
- Atteinte aux droits et libertés probable : **non établie**.
- Conclusion proposée : incident **sans violation de données constatée** ; notification à la CNIL non requise en l'état. Décision à confirmer par la présidente. Si un compte inconnu apparaissait par la suite, la notification (72 h) et l'information des personnes seraient à réévaluer immédiatement.

### 8. Suites
- Informer la présidente (qui décide, en tant que responsable de traitement).
- Principe du moindre privilège : l'association a choisi de garder plusieurs administrateurs (écart assumé, voir registre §8). Option de créer des comptes « Rédacteur » pour les usages éditoriaux.
- Mots de passe : certains comptes n'ont jamais changé de mot de passe depuis leur création ; recommandation de les renouveler.
- Contrôler périodiquement la liste des administrateurs.

## INC-02 : Données personnelles exposées par des routes GET de l'API

| Champ | Contenu |
|---|---|
| Date de la fiche | 18/11/2026 |
| Source des faits | Reconstitution en lecture seule (historique git + test GET en production, sans authentification) |

### 1. Constat
Plusieurs routes de lecture renvoyaient des données personnelles à des appelants non autorisés. Jamais exposés : mot de passe haché et jeton de réinitialisation (aucun `GET` ne les renvoyait).

| Route | Données exposées | Qui pouvait l'appeler | Période (dates de commits) | Correctif |
|---|---|---|---|---|
| `GET /api/users` | e-mail, nom, prénom, rôle, photo, biographie, dates, statut | Tout internaute, puis tout porteur d'un faux jeton | 10/08/2025 → 14/08/2026 | Contrôle complet du jeton, 14/08/2026 |
| `GET /api/users/[id]` | mêmes champs | idem | 10/08/2025 → 14/08/2026 | idem |
| `GET /api/comments` | e-mail, nom, prénom, photo, rôle des auteurs | Tout internaute (route publique à dessein) | 10/10/2025 → 18/11/2026 | Champ e-mail retiré, 18/11/2026 |
| `GET /api/contact` | e-mail, nom, prénom, sujet, message, date des visiteurs | Tout internaute | 14/08/2025 → 14/08/2026 | Accès restreint, 14/08/2026 |

Cause aggravante : jusqu'au 14/08/2026, le middleware vérifiait seulement qu'un jeton avait trois segments et une date d'expiration valide, sans vérifier la signature. Un faux jeton de forme valide passait.

### 2. Personnes concernées (ordres de grandeur)
- Comptes : 9 aujourd'hui, dont 4 existaient avant le 16/03/2026 et 8 avant le 14/08/2026. Des comptes supprimés ont pu être exposés sans que l'on puisse les compter.
- Commentaires : 2 commentaires seulement, tous deux écrits par la développeuse avec ses deux comptes (administrateur et utilisateur) pour tester le site ; aucune personne extérieure n'était concernée par cette route. Les deux commentaires de test ont été supprimés après vérification.
- Messages de contact : 21 messages de 2 expéditeurs distincts (19/08/2025 → 16/09/2025), avant la purge de 12 mois du 18/11/2026. Ce ne sont pas des titulaires de compte.

### 3. Mesures correctives
Contrôle d'accès et vérification de signature (14/08/2026), retrait du champ e-mail des commentaires, suppression de deux routes de test inutiles (`/api/test-db`, `/api/stats`, qui ne renvoyaient aucune donnée personnelle), purge des messages de contact de plus de 12 mois et suppression des colonnes IP/user-agent, purge automatique planifiée.

### 4. Vérification actuelle (18/11/2026, production)
Les routes protégées répondent 401, y compris avec un faux jeton. Les commentaires ne contiennent plus d'e-mail. Aucun e-mail, hash ni jeton n'apparaît dans les réponses testées.

### 5. Limites
- Exposition prouvée, exploitation non établie : aucun journal d'accès (hébergeur, base) n'a été consulté.
- Mise en production réelle (relevée dans l'historique de déploiements de l'hébergeur le 18/11/2026) : la production suivait la branche `test`. Les deux déploiements de production d'avril 2026 ne contenaient aucun correctif de sécurité (hors protection partielle de la liste des utilisateurs). Le premier déploiement de production contenant les correctifs du 14/08/2026 date du 15/08/2026. Les routes `users` et `contact` sont donc exposées jusqu'au 15/08/2026 environ (et non au 14/08). Les commentaires le sont jusqu'au 18/11/2026. L'hébergeur supprime d'anciens déploiements (rétention) : l'historique affiché peut être incomplet.
- Comptes et commentaires supprimés non dénombrables.

### 6. Évaluation (art. 33) : proposition
Données concernées : coordonnées (e-mail, nom) et, pour les messages de contact, un contenu libre dont la sensibilité est inconnue. Exposition établie, exploitation non établie, nombre de personnes limité (pour les commentaires, aucune personne extérieure). Conclusion proposée : risque pour les personnes **non établi comme élevé** ; décision de notification (CNIL, personnes) à prendre par la présidente après lecture. Si un indice d'exploitation apparaissait, réévaluer sans délai (72 h).

### 7. Suites
Informer la présidente ; confirmer les dates de mise en production ; décider de l'information éventuelle des 2 expéditeurs de messages de contact ; conserver cette fiche dans le registre des incidents.
