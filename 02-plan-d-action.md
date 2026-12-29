# Plan d'action RGPD : site d'une association

> **Version 3, validée par l'association.** État au 26/12/2026 (corrections déployées en production).
> **Statuts** : *Fait* = en production ; *Préparé* = correction écrite sur une branche, non déployée ; *À faire* ; *Accepté* = écart connu, conservé en connaissance de cause (justification donnée).
> **Gravité** : élevée = données exposées ou obligation légale non respectée ; moyenne = écart réel mais limité ; faible = amélioration.
> Aucune donnée réelle dans ce document.

## 1. Sécurité des données

| # | Constat | Risque | Gravité | Correction | Statut |
|---|---|---|---|---|---|
| 1 | L'API publique des commentaires renvoyait l'e-mail de chaque auteur | Divulgation de données personnelles à n'importe qui | Élevée | E-mail retiré de la réponse | Fait |
| 2 | Jetons de réinitialisation de mot de passe stockés en clair | Prise de contrôle d'un compte en cas de fuite de la base | Élevée | Stockage d'une empreinte SHA-256, expiration 1 h, usage unique | Fait |
| 3 | Mot de passe initial envoyé en clair par e-mail | Interception ou conservation dans une boîte mail | Élevée | Lien de définition du mot de passe | Fait |
| 4 | Rôle `Administrateur` par défaut en base et dans l'API ; formulaire de création qui crée toujours des administrateurs | Droits excessifs par défaut | Élevée | Liste blanche des rôles, défaut `Utilisateur`, sélecteur de rôle dans le formulaire | Fait |
| 5 | IP et user-agent collectés dans les messages de contact, jamais utilisés | Collecte inutile (minimisation) | Moyenne | Collecte supprimée, valeurs existantes effacées (SQL) | Fait |
| 6 | Messages de contact conservés sans limite | Conservation excessive | Moyenne | Purge à 12 mois (pg_cron) | Fait |
| 7 | Dossiers de fichiers (images, vidéos) listables par n'importe qui | Exposition de photos de personnes | Moyenne | Suppression de la politique de lecture trop large (SQL), puis nouveau contrôle du Security Advisor | Fait (nouveau contrôle du Security Advisor à refaire) |
| 8 | Fonctions du site exécutées à Washington D.C. | Transfert de données hors UE | Moyenne | `vercel.json` avec la région Paris (cdg1) | Fait (région Paris configurée ; vérification dans les journaux non réalisée) |
| 9 | Journaux serveur contenant e-mails, noms et corps de requêtes | Données personnelles dans des journaux non maîtrisés | Moyenne | Journaux nettoyés (conservation des seuls journaux de sécurité) | Fait |
| 10 | Fausse case « Je ne suis pas un robot » sans effet | Fausse impression de protection ; spam | Faible | Champ piège et limitation d'envois | Fait |

## 1 bis. Constats ajoutés pendant la mise en production

| # | Constat | Risque | Gravité | Correction | Statut |
|---|---|---|---|---|---|
| 28 | Route de création d'utilisateurs ouverte sans authentification, rôle accepté du client, défaut Administrateur (INC-01) | Création d'administrateurs par un tiers | Élevée | Contrôle d'accès, liste blanche, contrainte en base ; 5 administrateurs confirmés légitimes | Fait |
| 29 | Routes GET (utilisateurs, contact, commentaires) exposant e-mails et messages ; jetons non vérifiés par signature (INC-02) | Divulgation de données personnelles | Élevée | Vérification de signature, accès restreint, e-mail retiré | Fait |
| 30 | La production Vercel suivait la branche `test` : les correctifs sur `main` n'atteignaient pas le site | Correctifs non appliqués sans que personne ne le voie | Moyenne | Branche de production passée à `main`, redéploiement | Fait |
| 31 | Secrets de production disponibles dans les déploiements de test (dont la base de production) et stockés en clair | Fuite de secrets, accès à la base depuis des déploiements de test | Moyenne | Secrets limités à Production et marqués « Sensitive » | Fait |
| 32 | Sauvegardes locales de la base de production non chiffrées (Windows 11 Famille sans chiffrement du disque) | Fuite de données réelles en cas de perte ou de vol du PC | Moyenne | Archive 7z chiffrée AES-256, originaux supprimés, destruction à 30 jours | Fait (destruction le 18/12/2026) |
| 33 | Secrets jamais renouvelés depuis septembre 2025 | Compromission non détectée | Faible | Rotation du secret de session et du mot de passe de la base possible hors incident ; non réalisée | Accepté (26/12/2026) : les secrets n'ont pas été exposés par les incidents (ils sont côté serveur, limités à la production et marqués « Sensitive »), risque faible ; à renouveler en cas de doute ou d'incident |
| 34 | Défauts sur les commentaires : « Mes commentaires » cassé depuis le 15/08/2026 (variable de session supprimée), modération qui ignorait les réponses, e-mail de l'auteur encore renvoyé à la création et à la modification d'un commentaire | Fonctionnalité inutilisable, modération incomplète, données personnelles en trop | Moyenne | Lecture par cookie côté serveur, réponses comptées, e-mail retiré, 70 tests ; déployé le 18/11/2026 et vérifié à la main | Fait |
| 35 | Compte d'hébergement Vercel sans double authentification | Prise de contrôle du compte, donc de la production et de ses variables | Moyenne | Authentification à deux facteurs activée avec une application dédiée, codes de secours conservés hors dépôt | Fait (26/12/2026) |
| 36 | Région d'exécution des fonctions Vercel non vérifiée ; Security Advisor Supabase non recontrôlé | Données traitées hors zone prévue ; alerte non vue | Faible | Journaux de production : région Paris (cdg1) ; Advisor : 0 erreur, 0 alerte, 5 informations (RLS actif sans règle, accès direct par l'API publique refusé par défaut, voulu) | Fait (26/12/2026) |

## 2. Transparence et obligations légales

| # | Constat | Risque | Gravité | Correction | Statut |
|---|---|---|---|---|---|
| 11 | Politique de confidentialité inexacte (newsletter, cookies de mesure, « UE ») et liée depuis nulle part | Défaut d'information (article 13), affirmations fausses | Élevée | Nouvelle politique conforme au registre, lien réactivé | Fait |
| 12 | Mentions légales : bandeau et cookies de mesure annoncés mais inexistants ; directrice de la publication et hébergeur Supabase absents | Mentions fausses et incomplètes | Élevée | Mentions corrigées et complétées | Fait |
| 13 | Aucune information ni consentement à l'inscription et dans le formulaire de contact | Défaut d'information au moment de la collecte | Élevée | Case obligatoire à l'inscription, texte d'information sous le formulaire de contact | Fait |
| 14 | CGU incomplètes : champs vides, rien sur les comptes et les commentaires | Règles non opposables | Moyenne | Champs complétés, section « Comptes et commentaires » | Fait |
| 15 | Aucun contrat de sous-traitance (article 28) entre l'association et la développeuse | Obligation légale non respectée | Élevée | Addendum écrit et signé ; y clarifier la propriété du code source | Fait (signé le 26/12/2026) |
| 16 | Aucune procédure de violation de données ; exposition des e-mails (point 1) non consignée | Pas de réaction structurée en cas d'incident | Moyenne | Procédure et registre des violations ; incidents consignés ; présidente informée | Fait (registre INC-01 et INC-02, procédure rédigée, présidente informée) |
| 17 | Garanties de transfert vers des sociétés américaines non vérifiées | Transfert non encadré | Moyenne | Supabase : l'accord de traitement (DPA) fait partie de ses conditions d'utilisation, sans signature séparée, et son analyse d'impact des transferts est publiée (constaté sur le compte le 26/12/2026) ; Vercel réserve le sien aux plans Pro et Enterprise (voir écart 37) ; envoi des e-mails par un compte Gmail gratuit de l'association (voir écart 38) | Supabase : fait ; Vercel et Gmail : écarts documentés |
| 18 | Registre des traitements absent | Obligation légale (article 30) | Élevée | Registre rédigé | Fait (document) |

## 3. Écarts résiduels acceptés

| # | Écart | Justification de l'acceptation | Amélioration possible |
|---|---|---|---|
| 19 | 5 comptes administrateur sur 9 | Décision de l'association : tout administrateur peut en créer d'autres | Revue périodique des comptes, usage du rôle « rédacteur » pour les bénévoles qui publient |
| 20 | Pas de suppression de compte en libre-service ni d'export | Faible volume ; les droits s'exercent par e-mail auprès de l'association | Fonction de suppression et d'export |
| 21 | Suppression des comptes inactifs impossible | Pas de champ « dernière connexion » ; promesse retirée de la politique | Ajouter le champ, puis la suppression |
| 22 | Aucune sauvegarde (plan gratuit) | Contrainte du plan ; risque de perte limité vu l'usage du site | Sauvegarde manuelle chiffrée avant toute opération sur la base |
| 23 | Session de 7 jours non révocable côté serveur | Risque faible à cette échelle | Révocation des sessions |
| 24 | Mot de passe initial choisi par l'administrateur qui crée le compte | Il ne circule plus par e-mail | Laisser l'utilisateur définir seul son mot de passe |
| 25 | Anti-spam léger (champ piège, limites en mémoire) | Pas de service tiers voulu, enjeu faible | Anti-robot respectueux de la vie privée si le spam augmente |
| 26 | Copies des messages de contact dans la boîte mail de l'association | Hors du site, gérées par l'association | Règle de tri et suppression à 12 mois |
| 27 | Copies locales de la base chez la sous-traitante | Nécessaires à la maintenance | Archive chiffrée, détruite au 18/12/2026 |
| 37 | Hébergement sur le plan gratuit de Vercel, dont l'accord de traitement ne couvre que les plans Pro et Enterprise ; ses conditions autorisent l'usage du contenu hébergé pour entraîner des modèles d'IA | Pas de contrat article 28 avec l'hébergeur de l'application ; la base de données, elle, est chez Supabase | Écart connu : le site ne contient pas de données personnelles dans son code, elles sont dans la base ; décision du 26/12/2026 : rester sur l'offre gratuite, l'association n'utilisant pas le site au quotidien | Passer à un plan couvert, ou changer d'hébergeur d'application |
| 38 | Envoi des e-mails du site (réinitialisation de mot de passe, messages de contact) par un compte Gmail gratuit de l'association, sans accord de traitement de type responsable/sous-traitant | Les conditions générales de Google s'appliquent, pas de contrat article 28 | Petits volumes d'e-mails transactionnels, sans donnée sensible ; compte détenu par l'association elle-même ; décision du 26/12/2026 : rester sur l'offre gratuite | Service d'envoi proposant un accord de traitement, ou compte Google Workspace, si l'association souhaite le financer |

## 4. Reste à faire

Aucun point bloquant. Les écarts restants sont acceptés en connaissance de cause (section 3, écarts 37 et 38, et point 33) ; ils seront réexaminés si l'usage du site change ou en cas d'incident.

Faits depuis la version précédente : addendum article 28 signé (26/12/2026), accord de la présidente pour les incidents et le nom de l'association, archive de sauvegarde détruite, présidente informée des incidents, double authentification activée sur le compte Vercel, région des fonctions confirmée (Paris), Security Advisor recontrôlé, accord de traitement Supabase vérifié, compte d'envoi des e-mails identifié (écart 38 documenté), décisions d'accepter les écarts 37 et 38 et de ne pas renouveler les secrets (point 33).
