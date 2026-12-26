# Procédure de gestion des violations de données : site d'une association

> **BROUILLON v1**, version anonymisée et publiable. À valider par l'association.
> Je ne suis pas juriste. Références : articles 33 et 34 du RGPD, guide de la CNIL sur les violations de données.

## 1. Qu'est-ce qu'une violation ?

Un incident de sécurité qui entraîne, **de manière accidentelle ou illicite**, la destruction, la perte, l'altération, la divulgation ou l'accès non autorisé à des données personnelles du site. Exemples : un compte administrateur créé par un inconnu, des e-mails lisibles par n'importe qui, une sauvegarde perdue, une base supprimée par erreur.

## 2. Qui fait quoi

| Rôle | Qui | Responsabilité |
|---|---|---|
| Responsable de traitement | L'association (présidente) | Décide de notifier la CNIL et les personnes ; tient le registre des violations |
| Sous-traitante | La développeuse | Détecte, contient, enquête, informe l'association **sous 24 h** (addendum, article 3.7), propose une évaluation |

## 3. Les 6 étapes

1. **Détecter et noter l'heure.** Dès qu'un signe d'incident apparaît (alerte, comportement anormal, signalement d'un utilisateur, constat d'audit), noter la date et l'heure de la prise de connaissance. C'est le point de départ des délais.
2. **Contenir.** Arrêter la fuite sans effacer les preuves : fermer la route concernée, révoquer le compte ou le secret en cause, changer les mots de passe exposés, faire une copie de sauvegarde chiffrée avant d'agir sur la base.
3. **Informer l'association (sous 24 h).** Message écrit avec les faits connus : ce qui s'est passé, depuis quand, quelles données et combien de personnes, ce qui est déjà fait. Les inconnues sont dites comme telles.
4. **Évaluer le risque** pour les personnes (voir la grille du paragraphe 4).
5. **Décider et notifier.** L'association décide, avec l'appui de la développeuse :
   - **CNIL, sous 72 heures** après la prise de connaissance, si la violation est susceptible d'engendrer un risque pour les personnes (téléservice de notification de la CNIL). Si tout n'est pas connu, une notification initiale puis un complément sont possibles.
   - **Les personnes concernées**, sans retard indu, si le risque est **élevé**.
6. **Consigner et corriger.** Toute violation, même non notifiée, est inscrite dans le registre des incidents (faits, effets, mesures, justification de la décision). Chercher la cause racine, corriger, vérifier la correction, et mettre à jour le registre des traitements et le plan d'action.

## 4. Grille d'évaluation du risque

| Niveau | Critères | Décision type |
|---|---|---|
| Faible | Données peu sensibles, accès non établi, peu de personnes, corrigé vite | Consigner, pas de notification |
| Moyen | Coordonnées exposées à des tiers possibles, exploitation non démontrée | Décision de l'association à motiver par écrit ; notification CNIL à envisager |
| Élevé | Données sensibles, exploitation avérée, mots de passe en clair, usurpation possible | Notifier la CNIL et informer les personnes |

Éléments à peser : nature des données (un message de contact peut contenir une situation personnelle sensible), nombre de personnes, facilité d'identification, durée d'exposition, exploitation avérée ou non, mesures qui limitent l'effet (mots de passe hachés, correctif rapide).

## 5. Contenu de l'information aux personnes concernées

Ce qui s'est passé (en termes simples) ; quelles données ; les conséquences possibles ; ce que l'association a fait ; ce que la personne peut faire (changer de mot de passe, se méfier des messages inhabituels) ; un contact ([adresse de contact de l'association]) et la possibilité de saisir la CNIL.

## 6. Modèle de message de la développeuse à l'association

> Objet : Incident de sécurité sur le site, prise de connaissance le [date, heure]
> Faits : [ce qui s'est passé]. Période : [du … au …]. Données : [catégories]. Personnes : [nombre approximatif]. Origine : [cause connue ou inconnue].
> Mesures déjà prises : [liste]. Éléments encore inconnus : [liste].
> Évaluation proposée : [faible, moyen, élevé] parce que [raisons]. Décision à prendre : notification à la CNIL avant le [date et heure limites, 72 h après la prise de connaissance].

## 7. Exemples réels (anonymisés)

| Incident | Faits | Évaluation | Suites |
|---|---|---|---|
| INC-01 | Création d'administrateurs possible sans authentification pendant environ 12 mois | Exposition établie, exploitation non constatée (5 comptes administrateurs vérifiés) | Consigné ; correction ; décision de notification laissée à l'association |
| INC-02 | Routes de lecture exposant e-mails et messages de contact pendant environ 12 mois | Exposition établie, exploitation non établie (aucun journal d'accès sur la période) | Consigné ; correction ; décision laissée à l'association |

## 8. Prévention (réduire la probabilité et l'effet)

Liste blanche des rôles et contrôle des jetons côté serveur ; secrets en variables sensibles, limités à la production ; purge automatique des messages de contact (12 mois) ; revue périodique des comptes administrateurs ; sauvegardes locales chiffrées et détruites sous 30 jours ; journaux sans données personnelles.
