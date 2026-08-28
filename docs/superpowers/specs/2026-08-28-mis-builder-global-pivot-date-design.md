# MIS Builder — Date pivot globale centralisée

Date : 2026-08-28
Statut : Approuvé (voir historique de conversation)

## Contexte / Problème

Les rapports MIS Builder (`mis.report.instance`) utilisent des colonnes en mode
relatif (`mode=relative`), calculées à partir du champ `pivot_date` de chaque
instance de rapport (issu de son champ `date`, "Base date"). Chaque rapport a
son propre champ `date`, ce qui oblige à l'éditer rapport par rapport pour
faire avancer la date de référence de l'ensemble des rapports.

Objectif : un point unique et central qui pilote la `pivot_date` de **tous**
les rapports simultanément, avec comme valeur automatique par défaut le **1er
jour du mois calendaire courant**, tout en gardant la possibilité de forcer
ponctuellement une autre date (ex: rejouer un mois clôturé).

## Décisions validées avec l'utilisateur

- Une seule date globale pour tout le système (pas de groupes multiples).
- Tous les rapports sont obligatoirement liés à cette date globale (pas
  d'opt-out par rapport).
- Valeur automatique : 1er du mois courant, remise à jour automatiquement
  chaque mois par un cron.
- Override manuel possible à tout moment via un écran dédié (l'override est
  écrasé au prochain passage du cron, le 1er du mois suivant).
- Implémentation en **module d'extension séparé** (`mis_builder_global_pivot_date`),
  aucune modification du code core `mis_builder`, pour ne pas entrer en
  conflit avec les futures synchronisations depuis OCA/mis-builder.

## Conception

### Nouveau modèle `mis.report.global.date` (singleton)

- Champ unique `date` (Date, requis).
- `create()` surchargé : lève une erreur si un enregistrement existe déjà
  (garantit qu'il n'y a jamais qu'un seul enregistrement dans toute la
  base).
- Méthode utilitaire `_get_singleton()` : retourne l'enregistrement unique
  (le crée s'il n'existe pas encore, avec `date` = 1er du mois courant).
- Enregistrement initial créé via une donnée XML (`noupdate="1"`) à
  l'installation du module.
- Vue formulaire simple (un seul champ), accessible via un menu dédié
  (MIS Builder > Date de référence globale) qui ouvre directement cet
  enregistrement (pas de vue liste, pas de bouton "créer").
- Sécurité : lecture pour `base.group_user`, écriture pour
  `account.group_account_manager` — mêmes groupes que `mis.report.instance`
  dans le module core.

### Cron mensuel de remise à zéro

- `ir.cron` avec `interval_type="months"`, `interval_number=1`, premier
  `nextcall` fixé au 1er du mois suivant l'installation.
- Action : écrit `date = <premier jour du mois en cours>` sur le singleton.
- Effet : toute date forcée manuellement pendant le mois est automatiquement
  réinitialisée au 1er du mois suivant — comportement voulu ("override
  ponctuel").

### Extension de `mis.report.instance`

- Nouveau champ `global_date_id` (Many2one vers `mis.report.global.date`,
  `required=True`), valeur par défaut = singleton (via `_get_singleton()`).
- `_compute_pivot_date` réécrit avec
  `@api.depends("global_date_id.date")` :
  1. si le contexte contient `mis_pivot_date` (mécanisme déjà existant dans
     le core, inchangé) → priorité à cette valeur ;
  2. sinon → `pivot_date = global_date_id.date`.
- Effet : modifier `date` sur le singleton déclenche le recalcul Odoo natif
  de `pivot_date` (et donc de toutes les périodes relatives) sur **tous**
  les rapports en même temps, sans action supplémentaire.
- Le champ `date` ("Base date") d'origine est masqué dans le formulaire du
  rapport (vue héritée), devenu sans effet fonctionnel.

### Migration des rapports existants

- `post_init_hook` : à l'installation du module, tous les `mis.report.instance`
  existants sont rattachés explicitement au singleton (`global_date_id`
  renseigné en masse), pour éviter toute ambiguïté liée au calcul du
  défaut sur des lignes déjà en base.

## Hors périmètre

- Pas de gestion multi-groupes de dates pivot (une seule date pour tout le
  système, cf. décision validée).
- Pas de modification du core `mis_builder` (module d'extension uniquement).
- Le mécanisme YTD (`is_ytd`) et les colonnes de comparaison (`cmpcol`)
  existants ne sont pas modifiés ; ils continuent de fonctionner tels quels
  puisqu'ils dépendent uniquement de `pivot_date`, qui reste calculé de la
  même façon en amont.

## Points ouverts

- Aucun point ouvert bloquant identifié à ce stade.
