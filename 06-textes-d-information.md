# Mentions d'information : site d'une association

> **BROUILLON v1**, rédigé à partir du registre des traitements v3. À relire par la développeuse, puis à valider par l'association.
> Les crochets [ ] sont à compléter. Un ⚠ marque un point à confirmer avant publication. Rien ne doit être publié tant qu'il est faux ou incertain.

---

## A. Politique de confidentialité (page complète)

### 1. Qui est responsable de vos données ?

l'association, représentée par sa présidente.
Contact : [adresse de contact de l'association]. Adresse postale : [celle des mentions légales].

### 2. Quelles données, pourquoi et combien de temps ?

| Ce que vous faites | Données utilisées | Pourquoi | Base légale | Conservation |
|---|---|---|---|---|
| Créer un compte | Prénom, nom, e-mail, mot de passe (stocké sous forme hachée), photo et biographie (facultatives) | Gérer votre compte et vous permettre de commenter | Intérêt légitime de l'association | Tant que le compte existe ; suppression sur simple demande |
| Commenter un article | Contenu du commentaire, nom et prénom affichés | Permettre la discussion | Intérêt légitime | Tant que le compte et l'article existent |
| Réinitialiser votre mot de passe | Un lien temporaire envoyé par e-mail | Sécuriser votre compte | Intérêt légitime | 1 heure |
| Nous écrire (formulaire de contact) | Prénom, nom, e-mail, sujet, message | Répondre à votre demande | Intérêt légitime | 12 mois |
| Faire un don | Aucune donnée n'est conservée par ce site : vous êtes redirigé vers PayPal ou HelloAsso, qui appliquent leur propre politique de confidentialité | Permettre le don | Sans objet | Sans objet |

Nous n'envoyons pas de newsletter et nous n'utilisons aucun outil de mesure d'audience. Pour limiter le spam du formulaire de contact, une empreinte de votre adresse IP est conservée au plus une heure en mémoire du serveur, sans être enregistrée.

### 3. Cookies

Ce site utilise un seul cookie, nécessaire à la connexion (`mas_session`, 7 jours). Il ne sert ni à la publicité ni au suivi.
### 4. Qui reçoit vos données ?

- Les administrateurs de l'association, dans la limite de leurs fonctions.
- Nos prestataires techniques : Vercel (hébergement du site), Supabase (base de données, située à Paris), Google (envoi des e-mails), OVH (nom de domaine).

Ils n'utilisent pas vos données pour leurs propres besoins ⚠.

### 5. Vos données sortent-elles de l'Union européenne ?

Notre base de données est en France. Certains prestataires sont des sociétés américaines ; leurs engagements de protection sont décrits dans leurs accords de traitement [à vérifier et citer ⚠].

### 6. Vos droits

Vous pouvez demander l'accès à vos données, leur correction, leur effacement, la limitation ou l'opposition à leur traitement, et la portabilité de celles que vous nous avez fournies. Écrivez à [adresse de contact de l'association] : nous répondons sous un mois. Si vous estimez ne pas avoir obtenu satisfaction, vous pouvez saisir la CNIL (cnil.fr).

### 7. Sécurité

Les mots de passe sont stockés sous forme hachée (illisibles, même pour nous), l'accès aux données est limité selon les rôles et la base de données est protégée. Aucun système n'est infaillible : en cas de fuite de données vous concernant, nous vous informerons selon la loi.

*Dernière mise à jour : [date].*

---

## B. Textes courts à ajouter dans les formulaires

**Inscription** (case à cocher obligatoire) :

> ☐ J'ai lu et j'accepte les [conditions générales d'utilisation] et la [politique de confidentialité].
> l'association utilise vos données pour gérer votre compte. Vous pouvez exercer vos droits en écrivant à [adresse de contact de l'association].

**Contact** (texte sous le formulaire) :

> Les informations saisies servent uniquement à répondre à votre demande et sont conservées 12 mois. Responsable : l'association. En savoir plus et exercer vos droits : [politique de confidentialité].
> Merci de ne pas indiquer d'informations très sensibles (santé, situation administrative) dans ce message ⚠.

---

## C. Ce qu'il faut corriger dans les pages actuelles

La page `/politiquedeconfidentialite` existe déjà dans le code mais n'est liée depuis nulle part : la version A la **remplace**, puis on réactive le lien dans le pied de page. Les mentions légales sont, elles, visibles et à corriger.

1. Retirer la mention d'une **newsletter** si elle n'existe pas ⚠.
2. Retirer la mention de **cookies de mesure d'audience** et du **bandeau de cookies** s'ils n'existent pas ⚠.
3. Corriger « prestataires situés dans l'UE » : Vercel est américain.
4. Ajouter les prestataires manquants : Supabase, envoi d'e-mails, PayPal, comptes.
5. Faire figurer l'adresse e-mail de contact pour l'exercice des droits.
6. Aligner la durée de conservation affichée (12 mois) sur ce qui est réellement appliqué (suppression automatique à mettre en place).
