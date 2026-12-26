# Addendum de sous-traitance (article 28 du RGPD) et clause sur le code source

> **BROUILLON v1**, à relire par la développeuse puis à faire valider par la présidente de l'association. Je ne suis pas juriste : en cas de doute, faire relire par un juriste ou par la CNIL (modèles de clauses sur cnil.fr).
> Un ⚠ marque un choix proposé à valider. Les noms et adresses entre crochets sont à remplir dans la version signée ; la version publiée sur GitHub reste anonymisée.
> Cet addendum complète la facture et le cahier des charges existants.

## Parties

- **Le responsable de traitement** : l'association Maison d'Actions Solidaires, 12 rue de la Corne de Bœuf, 94500 Champigny-sur-Marne, représentée par Marie Flore Alvine NGUEMCHE, présidente. Appelée « l'association ».
- **La sous-traitante** : Rania AMIL, micro-entreprise de développement informatique, 26 rue de l'abbé glatz, 92600 Asnières-sur-seine. Appelée « la développeuse ».

## 1. Objet

La développeuse a réalisé le site de l'association, l'héberge et en assure la maintenance. À ce titre, elle traite des données personnelles **pour le compte de l'association et selon ses instructions**. Le présent addendum fixe les règles de ce traitement (article 28 du RGPD) et précise les droits sur le code source.

## 2. Description du traitement

| Élément | Contenu |
|---|---|
| Finalités | Fonctionnement du site : comptes, commentaires, publication d'actualités, formulaire de contact, envoi d'e-mails techniques |
| Nature des opérations | Hébergement, stockage en base, envoi d'e-mails, maintenance, sauvegarde ponctuelle |
| Personnes concernées | Visiteurs, utilisateurs inscrits, administrateurs, personnes citées dans les contenus |
| Catégories de données | Identité (prénom, nom), e-mail, mot de passe haché, photo et biographie facultatives, commentaires, messages de contact (contenu libre pouvant être sensible) |
| Durée | Pendant la mission ; conservation des données selon le registre des traitements de l'association (ex. messages de contact : 12 mois) |

## 3. Obligations de la développeuse

1. **Instructions** : traiter les données uniquement sur instruction documentée de l'association (y compris par e-mail). Si une instruction lui paraît contraire au RGPD, elle l'en informe.
2. **Confidentialité** : s'engager à la confidentialité et n'autoriser l'accès qu'aux personnes qui en ont besoin.
3. **Sécurité** (article 32) : appliquer les mesures de l'**annexe 1** et les maintenir à jour.
4. **Sous-traitants ultérieurs** : ne recourir qu'à ceux de l'**annexe 2**. Tout ajout ou remplacement est notifié à l'association, qui peut s'y opposer ⚠ (délai de 15 jours proposé).
5. **Transferts hors Union européenne** : ne pas transférer de données hors de l'UE sans garanties appropriées. Les prestataires de l'annexe 2 sont soumis à leurs accords de traitement ; la développeuse en conserve les références.
6. **Droits des personnes** : aider l'association à répondre aux demandes (accès, rectification, effacement, opposition, portabilité). Elle transmet toute demande reçue directement à l'association sous 5 jours ⚠.
7. **Violation de données** : informer l'association **dans les meilleurs délais, et au plus tard sous 24 heures** ⚠ après en avoir pris connaissance, avec les faits connus (nature, données et personnes concernées, mesures prises). La décision de notifier la CNIL (72 heures) et les personnes revient à l'association. La développeuse tient un registre des incidents.
8. **Assistance** : aider l'association pour son registre des traitements, ses analyses de risque et ses échanges avec la CNIL.
9. **Fin de mission** : à la demande de l'association ou à la fin de la mission, restituer les données et accès, puis détruire toute copie en sa possession dans un délai de **30 jours** ⚠, et en attester par écrit.
10. **Copies locales** : les copies de la base de production ne sont faites que pour une opération précise, sont conservées **chiffrées**, et détruites sous 30 jours.
11. **Audit** : permettre à l'association de vérifier le respect de ces règles (sur demande écrite, avec un préavis raisonnable).

## 4. Obligations de l'association

- Fournir ses instructions par écrit et informer la développeuse de tout changement utile (ex. nouveau traitement, nouvelle durée de conservation).
- Tenir son registre des traitements, fournir l'information aux personnes (politique de confidentialité) et décider des suites données aux incidents.
- Gérer les adresses e-mail et le nom de domaine dont elle est titulaire.

## 5. Droits sur le code source ⚠

1. **Propriété** : la développeuse reste propriétaire du code source du site.
2. **Droit d'utilisation** : l'association dispose d'un **droit d'utiliser le site**, sans limite de durée, pour ses activités.
3. **Modification et reprise** : l'association peut **faire modifier et maintenir le code par le prestataire de son choix**.
4. **Remise des éléments** : sur simple demande, ou à la fin de la mission, la développeuse remet à l'association le code source, la documentation utile et les accès à l'hébergement, ou les transfère à un compte désigné par l'association.
5. **Portfolio** : la développeuse peut présenter le code dans son portfolio (dépôt public), à condition de **n'y inclure aucune donnée réelle** de l'association ni de ses utilisateurs (comptes, messages, base de production, secrets). Le nom de l'association n'est cité qu'avec son accord ⚠.
6. **Composants tiers** : les bibliothèques libres utilisées restent soumises à leurs licences.

## 6. Comptes d'hébergement

Les comptes Vercel et Supabase sont, à la date de signature, au nom de la développeuse. Elle s'engage à les transférer ou à en donner l'accès à l'association selon l'article 5.4. Les secrets d'exploitation (clés, mots de passe) sont conservés dans l'espace sécurisé des prestataires, jamais dans le code ni dans un dépôt public.

## 7. Durée et résiliation

Le présent addendum s'applique pendant toute la durée de la mission et jusqu'à la restitution ou la destruction des données (article 3.9). Il peut être résilié par écrit par l'une ou l'autre partie, avec un préavis de ⚠ 30 jours.

Fait à [lieu], le [date], en deux exemplaires.

| Pour l'association | Pour la développeuse |
|---|---|
| Marie Flore Alvine NGUEMCHE, Présidente | Rania AMIL |
| Signature | Signature |

---

## Annexe 1 : mesures de sécurité

Mesures en place au 18/11/2026 (issues de l'audit du site) :

- Mots de passe stockés sous forme hachée (bcrypt) ; liens de réinitialisation stockés sous forme d'empreinte, valables 1 heure, à usage unique.
- Contrôle d'accès par rôle ; rôles limités à une liste (Utilisateur, Rédacteur, Administrateur), vérifiée côté serveur et en base.
- Session par cookie sécurisé (httpOnly, sameSite strict, secure).
- Protection de la base par RLS ; accès aux données réservé aux administrateurs.
- Échappement du contenu dans les e-mails, champ anti-spam et limitation des envois.
- Journaux serveur sans données personnelles.
- Suppression automatique des messages de contact après 12 mois et des jetons expirés.
- Secrets d'exploitation limités à l'environnement de production et marqués « sensibles ».
- Sauvegardes locales chiffrées, détruites sous 30 jours.
- Revue périodique de la liste des administrateurs (recommandée).

## Annexe 2 : sous-traitants ultérieurs

| Prestataire | Rôle | Localisation | Garanties à conserver |
|---|---|---|---|
| Vercel | Hébergement du site et des API | Région Paris (cdg1) configurée ⚠ ; société américaine | Accord de traitement des données (DPA) |
| Supabase | Base de données et stockage de fichiers | Paris (eu-west-3) ; société américaine | Accord de traitement des données (DPA) |
| Google (Gmail, SMTP) | Envoi des e-mails du site | États-Unis ⚠ | Accord de traitement des données (DPA) |

Hors de cet addendum : OVH (nom de domaine et boîte mail, contrat direct avec l'association), PayPal et HelloAsso (responsables de traitement pour leurs services de don).
