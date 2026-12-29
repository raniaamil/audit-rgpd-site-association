# Registre des traitements : site d'une association

> **Version 5, validée par l'association.** État au 18/11/2026 après déploiement des corrections en production. Sources : inventaire et vérification du code, schéma de la base, vérifications Supabase et Vercel.
> Un ⚠ marque un choix retenu avec l'association (hypothèse initiale). Sans ⚠, l'élément est issu du code ou de la base.
> Les corrections de sécurité sont déployées en production depuis le 18/11/2026 ; les incidents passés sont consignés dans le registre des incidents (INC-01, INC-02). Aucune donnée réelle dans ce document.

## 0. Responsable et sous-traitance

- **Responsable de traitement** : l'association (association), représentée par sa présidente et fondatrice. Contact : [adresse de contact de l'association] (adresse publique de l'association ; adresse postale : voir les mentions légales du site).
- **Sous-traitante** : la développeuse du site (micro-entreprise), qui l'a réalisé, l'héberge sur des comptes à son nom et l'exploite.
- **Contrat article 28** : aucun contrat complet à ce jour. Régularisation prévue (addendum).
- **Délégué à la protection des données** : non désigné, non obligatoire à cette échelle (petite association, pas de suivi à grande échelle).

## 1. Comptes utilisateurs et authentification

- **Finalité** : permettre de créer un compte, de se connecter, de commenter les articles ; permettre aux administrateurs de gérer le site.
- **Personnes concernées** : utilisateurs inscrits et administrateurs (neuf comptes à ce jour, aucun compte rédacteur).
- **Données** : prénom, nom, e-mail, mot de passe (haché en bcrypt), photo de profil et biographie (facultatives), rôle, dates d'inscription et de modification, statut actif.
- **Cookie** : un seul, `mas_session`, pour l'authentification (7 jours, httpOnly, sameSite strict, secure en production).
- **Base légale** ⚠ : intérêt légitime de l'association (fournir l'espace de compte demandé par la personne). Le contrat n'est pas retenu tant que les CGU ne sont pas acceptées à l'inscription.
- **Destinataires** : administrateurs (accès à tous les comptes) ; la bio de l'auteur est publique sur la page de chaque article, la photo sous les commentaires.
- **Transferts hors UE** : base de données à Paris, mais les fonctions du site s'exécutent à Washington D.C. (Vercel, région iad1) : les données traversent donc des serveurs américains. Vercel et Supabase sont des sociétés américaines (garanties à vérifier ⚠). `vercel.json` fixe la région cdg1 (Paris), déployée le 18/11/2026 ⚠ à confirmer dans les journaux de fonctions. Le middleware et les fichiers statiques restent servis par le réseau mondial de Vercel.
- **Durée de conservation** ⚠ : proposition = durée de vie du compte, puis suppression après 3 ans d'inactivité. Aucune suppression automatique, aucune suppression de compte par l'utilisateur (sur demande), session de 7 jours non révocable côté serveur (**écarts acceptés**).
- **Mesures de sécurité** : mots de passe hachés, RLS activée, accès par rôle, rôle forcé à « Utilisateur » à l'inscription publique, liste blanche de rôles côté API et contrainte `CHECK` en base, défaut en base « Utilisateur » (18/11/2026).
- **Écarts constatés** : les mentions légales annoncent un bandeau de cookies et des cookies de mesure qui n'existent pas ; une page de politique de confidentialité existe dans le code mais n'est liée depuis nulle part, et elle affirme une newsletter, des cookies de mesure et un hébergement « dans l'UE » que rien ne démontre. Corrigé le 18/11/2026 : nouvelle politique liée dans le pied de page, case d'information à l'inscription, mentions légales rectifiées. L'API publique expose la photo et la bio des auteurs, y compris celles liées aux brouillons. Voir INC-01 (création d'administrateurs sans authentification) et INC-02 (e-mails exposés par des routes de lecture).

## 2. Réinitialisation du mot de passe et lien de bienvenue

- **Finalité** : permettre de définir ou de redéfinir son mot de passe.
- **Personnes concernées** : titulaires de comptes.
- **Données** : identifiant du compte, jeton, date d'expiration, état « utilisé » ; e-mail contenant un lien. Le lien de bienvenue n'est envoyé que pour les comptes créés par un administrateur.
- **Base légale** ⚠ : intérêt légitime (sécurité des comptes).
- **Destinataires** : le titulaire du compte ; Google (envoi par SMTP Gmail).
- **Durée** : le jeton expire après 1 heure ; purge horaire automatique des jetons utilisés ou expirés (pg_cron).
- **Mesures de sécurité** : jeton à usage unique. Corrigé le 18/11/2026 : jetons stockés sous forme d'empreinte SHA-256 et mot de passe initial remplacé par un lien de définition (avant : jetons en clair, mot de passe envoyé en clair).

## 3. Publication d'actualités et d'événements

- **Finalité** : informer le public des activités de l'association.
- **Personnes concernées** : auteurs (administrateurs) ; personnes citées, photographiées ou filmées dans les contenus ⚠.
- **Données** : texte, type (dont « témoignage »), images, vidéos, auteur, lieu, nombre de places, étiquettes. Photos, vidéos et témoignages peuvent révéler l'identité ou la situation de personnes ⚠.
- **Base légale** ⚠ : intérêt légitime pour la communication de l'association ; accord des personnes identifiables (droit à l'image).
- **Destinataires** : le public (site en accès libre) ; Supabase (stockage des fichiers).
- **Durée** ⚠ : tant que le contenu est publié, à définir avec l'association.
- **Mesures de sécurité** : téléversement réservé aux administrateurs ; noms de fichiers aléatoires. Les politiques Storage permettant le listing complet ont été supprimées le 18/11/2026 ; les images publiques restent accessibles.
- **Inscriptions aux événements** : aucune donnée collectée par un formulaire dédié. Le bouton renvoie vers le formulaire de contact : les inscriptions arrivent comme messages de contact (traitement 5).

## 4. Commentaires

- **Finalité** : permettre aux utilisateurs inscrits de commenter les articles.
- **Personnes concernées** : utilisateurs inscrits.
- **Données** : contenu (3 à 2000 caractères), lien vers l'auteur (nom, prénom, photo et rôle affichés), dates, commentaire parent.
- **Base légale** ⚠ : intérêt légitime (espace de discussion demandé par la personne).
- **Destinataires** : le public (lecture ouverte) ; administrateurs (modération).
- **Durée** : supprimés en cascade avec le compte ou l'article.
- **Mesures de sécurité** : longueur limitée, modération par les administrateurs. L'API publique renvoyait l'e-mail des auteurs : corrigé le 18/11/2026 (voir INC-02).

## 5. Formulaire de contact

- **Finalité** : répondre aux personnes qui écrivent à l'association, y compris pour s'inscrire à un événement.
- **Personnes concernées** : visiteurs du site.
- **Données** : prénom, nom, e-mail, sujet, message libre (peut contenir des informations très sensibles sur la situation de la personne ⚠), statut de traitement. Adresse IP et user-agent étaient collectés mais jamais utilisés : colonnes supprimées en base le 18/11/2026. Une empreinte de l'adresse IP est gardée au plus une heure en mémoire du serveur pour limiter le spam, sans enregistrement en base. Les journaux du serveur ont été nettoyés (plus de nom ni d'e-mail).
- **E-mails envoyés** : un e-mail à la boîte de l'association (nom, e-mail, sujet, message) et un accusé au visiteur (prénom, sujet, copie du message).
- **Base légale** ⚠ : intérêt légitime (répondre aux demandes reçues).
- **Destinataires** : administrateurs ; boîte mail de l'association (gérée par elle) ; Google (SMTP Gmail).
- **Durée** : 12 mois. Purge quotidienne automatique en base (pg_cron, 03:15), première purge effectuée le 18/11/2026 ; les copies reçues dans la boîte mail de l'association ne sont pas purgées (**écart accepté**).
- **Mesures de sécurité** : accès réservé aux administrateurs, RLS activée sur la table.
- Corrigé le 18/11/2026 : texte d'information et lien vers la politique ajoutés ; l'imitation de case « Je ne suis pas un robot » (sans effet) est remplacée par un champ piège et une limitation d'envois.

## 6. Dons

- **Finalité** : permettre de faire un don à l'association.
- **Données traitées par le site** : aucune. Le site renvoie vers PayPal (bouton) ou vers HelloAsso (QR code) par des liens sortants, rien n'est stocké. Les dons par chèque ou virement se font hors du site.
- **PayPal et HelloAsso** : responsables de traitement pour leur propre service de paiement.
- **Hors périmètre** : la gestion des dons côté association (comptabilité, reçus).

## 7. Hébergement, e-mails et journaux techniques

- **Finalité** : faire fonctionner, sécuriser et assurer la disponibilité du site.
- **Données** : adresses IP et métadonnées de connexion enregistrées par les prestataires ⚠. Quatre types d'e-mails passent par SMTP (contact, accusé de réception, réinitialisation, bienvenue). Aucun outil de mesure d'audience dans le code.
- **Base légale** ⚠ : intérêt légitime (fonctionnement et sécurité).
- **Durée** ⚠ : selon les prestataires. Aucune sauvegarde sur le plan gratuit. Variables d'environnement : secrets sensibles limités à l'environnement de production et marqués « Sensitive » le 18/11/2026 (avant : disponibles aussi dans les déploiements de test, dont la base de production). La production suit désormais la branche `main`. Copies locales de la base : archive chiffrée (AES-256), détruite au plus tard le 18/12/2026.

### Sous-traitants ultérieurs et transferts

| Prestataire | Rôle | Localisation | Point de contrôle |
|---|---|---|---|
| Vercel | Hébergement du site et exécution des API | Fonctions API : région cdg1 (Paris) configurée le 18/11/2026 (auparavant iad1, Washington D.C.) ; middleware et fichiers statiques sur le réseau mondial ; société américaine | Accord de traitement signé, garanties de transfert |
| Supabase | Base de données et stockage de fichiers | Paris (eu-west-3) ; société américaine | Accord de traitement signé, accès par la société mère |
| Google (Gmail, SMTP) | Envoi des e-mails | États-Unis ⚠ | Accord de traitement signé |
| OVH | Nom de domaine et boîte mail (gérés par l'association) | UE ⚠ | Rattachement au registre de l'association |
| PayPal, HelloAsso | Liens de don (bouton, QR code) | n/a | Responsables de traitement propres |

## 8. Points validés avec la fondatrice

1. Les durées de conservation proposées ont été validées.
2. Les bases légales retenues ont été validées.
3. **Les comptes administrateur** : cinq comptes sur neuf ont tous les droits (dont la lecture des messages de contact). Qui a réellement besoin de ce rôle ? Les 5 comptes ont été confirmés le 18/11/2026 comme appartenant à des bénévoles. Le rôle « rédacteur » existe et n'est utilisé par personne. **Décision de l'association** : tout administrateur peut en créer d'autres ; risque accepté, avec revue périodique des comptes recommandée.
4. Les autorisations de droit à l'image pour les photos, vidéos et témoignages ont été vérifiées avec la fondatrice.
5. La question de l'existence réelle d'une newsletter ou d'un outil de mesure d'audience, mentionnés dans les textes légaux mais absents du code, a été tranchée.
6. La question du contenu externe éventuellement déjà présent dans les articles a été tranchée.
