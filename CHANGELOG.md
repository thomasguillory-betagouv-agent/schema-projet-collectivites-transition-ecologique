# Changelog

## Modifications depuis la diffusion au comité du 11/12/2026 (non publiées)

Changements faits à la version 1.0.0 après son envoi au comité du schéma pour avis, le 11 décembre 2026. Ils seront repris dans la version publiée.

### 11/12/2026 (après l'envoi)

Faites le jour de l'envoi, après le courriel de 16 h 52, qui ne renvoyait qu'au support de présentation.

- Envoi de plusieurs objets : un tableau JSON dont chaque élément est un projet ou un financement seul, ou du JSON Lines, un objet par ligne (§3). Le support ne disait pas comment regrouper plusieurs objets.
- Le financement a deux champs de rattachement au lieu d'un : `plan` (clé d'un plan) et `fiche` (clé d'une fiche action), car un plan et une fiche d'une même source peuvent avoir le même identifiant (§4.2). Un financement est toujours rattaché à un projet, à un plan ou une fiche, ou à son bénéficiaire (`beneficiaireSiren` ou `beneficiaireSiret`) (§3.2).
- Un lien entre un projet et un plan ou une fiche, envoyé par une source, a le `statutLien` `Confirmé` d'emblée ; `Proposé` et `Infirmé` ne concernent que les liens que l'API propose (§4.2).
- Label `Budget vert` : l'axe (atténuation, adaptation, eau, économie circulaire, pollutions, biodiversité) est porté par `code`, dans la nouvelle liste `axe-budget-vert.csv`, et `valeur` (`Favorable`, `Neutre`, `Défavorable`, `Non coté`) est vide pour les autres nomenclatures (§4.5).
- Module Instruction : `tauxAide` est un pourcentage de 0 à 100, borné dans le schéma (§4.6).
- Les listes de valeurs du schéma (statut, forme de l'aide, finalité, phase, nature du projet et les autres listes de la spécification) sont des vocabulaires fermés : elles ne changent qu'avec une nouvelle version du schéma, à la différence des référentiels (§3.4).
- Diffusion : chaque provenance d'un projet servi porte un `apport` (`Projet`, `Fiche action`, `Plan`, `Financement` ou `Marché`), qui dit ce que la source a apporté (§5.1).
- Diffusion : tout financement sans projet connu donne un projet déduit qui le contient, reconnaissable au fait que toutes ses provenances ont l'`apport` `Financement` (§5.1, §6). Les financements rattachés à un plan ou en attente de rattachement ne sont plus servis par une ressource à part : chaque financement est servi dans un projet (§5.1).
- Diffusion : nouveau champ `porteurProtection`, `Personne physique` ou `Nature inconnue` quand la ligne est servie réduite, vide sinon (absent ou null, comme tout champ vide) (§5.1, §5.4).
- Protection des personnes : elle s'applique aussi au bénéficiaire d'une aide et au membre d'un consortium, personne physique ou de nature inconnue ; ni leur SIRET ni leur SIREN ne sont servis (§5.4).
- Module Consortium : l'usage n'est plus présenté comme nommé (SGPE) mais « à confirmer », et une question est ajoutée au SGPE dans les points ouverts (§1.2, §9, point 11).

### 15/12/2026

- Ajout de `dispositifCode` au financement (champ facultatif, texte), à l'échange et à la diffusion : le code que la source donne à son dispositif (ligne de programme d'une agence de l'eau, code d'intervention de la PAC, code CCI d'un programme Kohesio, code d'un dispositif de l'ADEME). Raison : c'est une donnée de la source, non calculée, dont dépendent deux lectures du tableau de bord du SGPE : la ligne de programme d'une agence de l'eau sert à la rattacher à un levier, et le code d'intervention de la PAC sert à retenir l'intervention IV.3 du FEAGA.

## 1.0.0 (en consultation, non publiée)

Version soumise aux partenaires ; les retours sont attendus avant le 18 décembre 2026. Elle remplace la version 0.1.0 publiée sur ce dépôt, et la version 0.2.0 proposée dans la PR #2, qui n'a pas été publiée. Ces changements sont cassants.

### Format

- Passage de Frictionless (Table Schema et Data Package) à JSON Schema, draft 2020-12 : `schema.json` (profil d'échange) et `diffusion.json` (profil de diffusion), déclarés dans `schemas.yml`.
- La spécification, `specification.md`, fait référence ; les fichiers JSON Schema en sont la forme machine.
- Un envoi de plusieurs objets est un tableau JSON ; le format JSON Lines, un objet par ligne, est aussi accepté.
- Retrait de `datapackage.json`, `projets-territoire/` et `collectivites/`.

### Modèle

- Deux objets : le projet et le financement. Un financement s'envoie dans son projet, ou seul avec la clé de son projet.
- La table des collectivités disparaît. Le porteur est identifié par son SIRET, son SIREN ou son RNA ; la collectivité dont le projet relève, par `collectiviteResponsableSiren`.
- Le lieu du projet est dans `implantation`, en codes préfixés `COM-`, `DEP-` ou `REG-`, jamais au siège du porteur.
- Le financement est aligné sur la base des aides : `aideId`, `financeur`, `instructeur`, `programme`, `formeAide`, `finalite`, et un statut commun en sept valeurs qui garde le libellé d'origine.
- Les montants sont en euros ; les coûts sont hors taxes et leur nom finit par `HT`.
- Les besoins plus spécifiques sont des modules : plans et fiches, programmes et contrats, plan de financement, labels, instruction, consortium, indicateurs.
- Le profil de diffusion décrit ce que l'API ajoute : provenances et leur apport, origines, ouverture de chaque ligne, bloc `instruction` réservé aux services de l'État, protection des personnes physiques et des porteurs de nature inconnue (`porteurProtection`), projets déduits d'un financement.
- Le §8 de la spécification donne la correspondance avec la v0.2, champ par champ.

### Listes de valeurs

- `reference-data/` contient les listes de valeurs de la v1, une par fichier CSV (`code`, `libelle`, `definition`).
- Les référentiels des compétences M57 et des leviers SGPE de la v0.1 sont retirés : ils relèvent des nomenclatures de classification tenues par l'API (§3.4 de la spécification). Ils restent disponibles dans le tag `v0.1.0`.

### Contrôles

- L'intégration continue vérifie les schémas, les exemples valides et invalides, la concordance des listes de valeurs avec les schémas, et la cohérence de la version.

## 0.1.0 (2025-04-28)

- Version initiale du schéma pour les projets et les collectivités
- Structure organisée avec des dossiers dédiés pour chaque entité (projets et collectivités)
- Fichiers CSV d'exemple pour les deux entités
- Intégration des référentiels comme ressources dans le data package
  - Référentiel des compétences des collectivités M57 (CSV et JSON)
  - Référentiel des leviers SGPE de la transition écologique (CSV)
- Schémas configurés pour utiliser les référentiels avec foreign keys appropriées
- Documentation complète de la structure et de l'utilisation
