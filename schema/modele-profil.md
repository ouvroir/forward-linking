# Modèle de données — profil CollectiveAccess `D_partement_d_anthropologie_-_Universit_de_Montr_al`

Généré depuis `schema/export_schemaCA.xml` (Profile created on October 14 2025 at 13:07:31).

Légende : une classe par table CollectiveAccess ; une sous-classe par type d'enregistrement portant des attributs propres à ce type ; `<<dataType>>` = élément conteneur (Container) et ses sous-éléments ; `List~code~` = liste de vocabulaire. Multiplicité `[min..max]` issue des réglages `min/maxAttributesPerRow` (max `0` = illimité).

Seuls les attributs **placés dans au moins un écran de saisie** sont représentés (275 sur 507 restrictions déclarées) : les autres sont définis dans le profil mais non saisissables.

## 1. Vue d'ensemble : tables et relations

Libellé d'association = types de relation (au-delà de 3, voir le tableau qui suit).

```mermaid
classDiagram
  direction LR
  ca_representation_annotations "*" -- "*" ca_entities : depicts, describes
  ca_representation_annotations "*" -- "*" ca_objects : depicts, illustrated
  ca_representation_annotations "*" -- "*" ca_occurrences : depicts, describes
  ca_representation_annotations "*" -- "*" ca_places : depicts, describes
  ca_representation_annotations "*" -- "*" ca_list_items : describes
  ca_collections "*" -- "*" ca_collections : related
  ca_collections "*" -- "*" ca_list_items : described
  ca_entities "*" -- "*" ca_collections : related
  ca_entities "*" -- "*" ca_occurrences : 8 types
  ca_entities "*" -- "*" ca_places : 5 types
  ca_entities "*" -- "*" ca_list_items : described, related
  ca_entities "*" -- "*" ca_entities : related, child, spouse
  ca_list_items "*" -- "*" ca_list_items : related
  ca_object_lots "*" -- "*" ca_collections : part_of
  ca_object_lots "*" -- "*" ca_entities : donor, provider
  ca_object_lots "*" -- "*" ca_occurrences : related
  ca_object_lots "*" -- "*" ca_places : originates
  ca_objects "*" -- "*" ca_collections : part_of
  ca_objects "*" -- "*" ca_entities : 19 types
  ca_objects "*" -- "*" ca_objects : 18 types
  ca_objects "*" -- "*" ca_occurrences : 18 types
  ca_objects "*" -- "*" ca_places : 16 types
  ca_objects "*" -- "*" ca_list_items : described, depicts
  ca_occurrences "*" -- "*" ca_occurrences : related
  ca_occurrences "*" -- "*" ca_list_items : describes, subject
  ca_places "*" -- "*" ca_collections : location
  ca_places "*" -- "*" ca_occurrences : location
  ca_places "*" -- "*" ca_places : related
  ca_places "*" -- "*" ca_list_items : describes
  ca_object_representations "*" -- "*" ca_entities : creator, rights_holder
  ca_object_representations "*" -- "*" ca_occurrences : link
  ca_object_representations "*" -- "*" ca_places : depicts
  ca_object_representations "*" -- "*" ca_list_items : subject
  ca_objects "*" -- "*" ca_storage_locations : stockage, Ancien
  ca_object_lots "*" -- "*" ca_storage_locations : related
  ca_loans "*" -- "*" ca_objects : loan
  ca_loans "*" -- "*" ca_entities : lender, borrower, authorizer
  ca_movements "*" -- "*" ca_objects : part
  ca_movements "*" -- "*" ca_object_lots : part
  ca_movements "*" -- "*" ca_entities : authorizer, mover
  ca_loans "*" -- "*" ca_movements : location
  ca_tour_stops "*" -- "*" ca_objects : related
  ca_tour_stops "*" -- "*" ca_entities : subject
  ca_tour_stops "*" -- "*" ca_places : related
  ca_tour_stops "*" -- "*" ca_occurrences : related
  ca_tour_stops "*" -- "*" ca_collections : part
  ca_tour_stops "*" -- "*" ca_list_items : subject
  ca_tour_stops "*" -- "*" ca_tour_stops : related
  ca_object_representations "*" -- "*" ca_collections : depicts
  ca_object_representations "*" -- "*" ca_storage_locations : depicts
  ca_object_representations "*" -- "*" ca_object_representations : depicts
  ca_loans "*" -- "*" ca_collections : related
  ca_loans "*" -- "*" ca_object_lots : related
  ca_loans "*" -- "*" ca_occurrences : related
  ca_loans "*" -- "*" ca_places : related
  ca_loans "*" -- "*" ca_storage_locations : related
  ca_loans "*" -- "*" ca_list_items : related
  ca_loans "*" -- "*" ca_loans : related
  ca_movements "*" -- "*" ca_collections : related
  ca_movements "*" -- "*" ca_occurrences : related
  ca_movements "*" -- "*" ca_places : related
  ca_movements "*" -- "*" ca_storage_locations : related
  ca_movements "*" -- "*" ca_list_items : related
  ca_movements "*" -- "*" ca_movements : related
  ca_places "*" -- "*" ca_storage_locations : related
  ca_occurrences "*" -- "*" ca_storage_locations : related, empl
  ca_storage_locations "*" -- "*" ca_list_items : related
  ca_storage_locations "*" -- "*" ca_storage_locations : related
  ca_object_lots "*" -- "*" ca_object_representations : part
  ca_loans "*" -- "*" ca_object_representations : lender
  ca_movements "*" -- "*" ca_object_representations : part
  ca_object_lots "*" -- "*" ca_object_lots : related
```

| Relation | Types de relation |
|---|---|
| ca_representation_annotations — ca_entities | depicts, describes |
| ca_representation_annotations — ca_objects | depicts, illustrated |
| ca_representation_annotations — ca_occurrences | depicts, describes |
| ca_representation_annotations — ca_places | depicts, describes |
| ca_representation_annotations — ca_list_items | describes |
| ca_collections — ca_collections | related |
| ca_collections — ca_list_items | described |
| ca_entities — ca_collections | related |
| ca_entities — ca_occurrences | attended, curator, eo_auditor, conservator, valuer, recoleur, valideur, intervenant_campagne |
| ca_entities — ca_places | birthplace, residence, workplace, ownership, built_by |
| ca_entities — ca_list_items | described, related |
| ca_entities — ca_entities | related, child, spouse |
| ca_list_items — ca_list_items | related |
| ca_object_lots — ca_collections | part_of |
| ca_object_lots — ca_entities | donor, provider |
| ca_object_lots — ca_occurrences | related |
| ca_object_lots — ca_places | originates |
| ca_objects — ca_collections | part_of |
| ca_objects — ca_entities | collecteur, creation_createur, creation_fabricant, origine_preteur, proprietaire, creation_producer, creation_auteur, origine_donateur, origine_testateur, origine_vendeur, origine_commanditaire, decouvreur, depositaire, executant, graveur, Artisan, Utilisateur, Conservateur, catalogueur |
| ca_objects — ca_objects | hasFormat, hasPart, hasVersion, isFormatOf, isPartOf, isReferencedBy, isReplacedBy, isRequiredBy, isVersionOf, references, relation, replaces, requires, source, related, similar, duplicate, part_of |
| ca_objects — ca_occurrences | hasFormat, hasPart, hasVersion, isFormatOf, isPartOf, isReferencedBy, isReplacedBy, isRequiredBy, isVersionOf, references, relation, replaces, requires, source, depicts, used, describes, recole |
| ca_objects — ca_places | created, origine, field_collection, located, depicts, describes, ownership_place, production_place, venue, conservation_place, decouverte, utilisation, collecte, recolte, publication, origine_incertain |
| ca_objects — ca_list_items | described, depicts |
| ca_occurrences — ca_occurrences | related |
| ca_occurrences — ca_list_items | describes, subject |
| ca_places — ca_collections | location |
| ca_places — ca_occurrences | location |
| ca_places — ca_places | related |
| ca_places — ca_list_items | describes |
| ca_object_representations — ca_entities | creator, rights_holder |
| ca_object_representations — ca_occurrences | link |
| ca_object_representations — ca_places | depicts |
| ca_object_representations — ca_list_items | subject |
| ca_objects — ca_storage_locations | stockage, Ancien |
| ca_object_lots — ca_storage_locations | related |
| ca_loans — ca_objects | loan |
| ca_loans — ca_entities | lender, borrower, authorizer |
| ca_movements — ca_objects | part |
| ca_movements — ca_object_lots | part |
| ca_movements — ca_entities | authorizer, mover |
| ca_loans — ca_movements | location |
| ca_tour_stops — ca_objects | related |
| ca_tour_stops — ca_entities | subject |
| ca_tour_stops — ca_places | related |
| ca_tour_stops — ca_occurrences | related |
| ca_tour_stops — ca_collections | part |
| ca_tour_stops — ca_list_items | subject |
| ca_tour_stops — ca_tour_stops | related |
| ca_object_representations — ca_collections | depicts |
| ca_object_representations — ca_storage_locations | depicts |
| ca_object_representations — ca_object_representations | depicts |
| ca_loans — ca_collections | related |
| ca_loans — ca_object_lots | related |
| ca_loans — ca_occurrences | related |
| ca_loans — ca_places | related |
| ca_loans — ca_storage_locations | related |
| ca_loans — ca_list_items | related |
| ca_loans — ca_loans | related |
| ca_movements — ca_collections | related |
| ca_movements — ca_occurrences | related |
| ca_movements — ca_places | related |
| ca_movements — ca_storage_locations | related |
| ca_movements — ca_list_items | related |
| ca_movements — ca_movements | related |
| ca_places — ca_storage_locations | related |
| ca_occurrences — ca_storage_locations | related, empl |
| ca_storage_locations — ca_list_items | related |
| ca_storage_locations — ca_storage_locations | related |
| ca_object_lots — ca_object_representations | part |
| ca_loans — ca_object_representations | lender |
| ca_movements — ca_object_representations | part |
| ca_object_lots — ca_object_lots | related |

## 2. `ca_objects`

```mermaid
classDiagram
  direction TB
  class ca_objects {
    -accessrestrict : Text [0..1]
    -accruals : Text [0..1]
    -acqinfo : acqinfo [0..*]
    -adminbiohist : Text [0..1]
    -altformavail : Text [0..1]
    -anciennes_appartenances : Text [0..1]
    -anciennes_attributions : Text [0..*]
    -anciensDepots : Text [0..1]
    -appraisal : Text [0..*]
    -arrangement : Text [0..1]
    -avisScientifiques : avisScientifiques [0..*]
    -bibliography : Text [0..*]
    -clauses_particulieres : Text [0..1]
    -comments : Text [0..*]
    -conservationRefNo : Text [0..*]
    -constatEtat : constatEtat [0..*]
    -copyright_notice : Text [0..*]
    -credits_photo : Text [0..*]
    -custohist : Text [0..1]
    -dateMillesime : dateMillesime [0..*]
    -datePeriod : Text [0..*]
    -date_affectation : DateRange [0..1]
    -date_inscriptiondepot : DateRange [0..1]
    -date_inventaire : DateRange [0..1]
    -date_priseencharge_bien : DateRange [0..*]
    -date_ref_acteAcquisition : date_ref_acteAcquisition [0..1]
    -date_ref_acteDepot : date_ref_acteDepot [0..1]
    -date_ref_actefinDepot : date_ref_actefinDepot [0..1]
    -date_restitution_depot : DateRange [0..1]
    -description : Text [1..*]
    -descrules : Text [0..1]
    -dim_remarques : Text [1..1]
    -dimensions : dimensions [0..*]
    -discipline : List~Discipline~ [1..*]
    -domaine : List~dmf_lexdomn~ [0..*]
    -element_decoratif : element_decoratif [0..*]
    -epoque : List~dmf_lexepoq~ [0..*]
    -exposition : Text [0..*]
    -external_link : external_link [0..*]
    -fonctions : Text [0..*]
    -genese : List~dmf_lexgene~ [0..*]
    -geoHistorique : Text [0..1]
    -geonames : GeoNames [0..*]
    -georeference : Geocode [0..*]
    -historique : Text [0..*]
    -inscription_c : inscription_c [0..*]
    -inv_registres_ssinventaire_c : inv_registres_ssinventaire_c [0..1]
    -langmaterial : langmaterial [0..*]
    -lcsh_terms : LCSH [0..*]
    -mention_source : Text [1..1]
    -nombre_objets : Integer [1..1]
    -nombre_parties_composantes : Integer [1..1]
    -note : Text [0..*]
    -objectProductionDateC : objectProductionDateC [0..*]
    -onomastique : Text [0..1]
    -originalsloc : Text [0..1]
    -otherNumber : otherNumber [0..*]
    -otherfindingaid : Text [0..1]
    -physaccessrestrict : Text [0..1]
    -physicalDescription : Text [0..*]
    -precisionFonction : Text [0..1]
    -prix : Currency [1..*]
    -processinfo : DateRange [0..*]
    -redacteur : Text [0..*]
    -registre_c : registre_c [0..*]
    -relatedmaterial : Text [0..1]
    -reproduction : Text [0..1]
    -scopecontent : Text [0..1]
    -site_numero : Integer [1..1]
    -site_type : List~dmf_lexsite~ [0..*]
    -statut_juridique : List~dmf_lexstat~ [0..1]
    -style : List~dmf_lexepoq~ [0..*]
    -techaccessrestrict : Text [0..1]
    -type_propriete : List~propriete~ [0..1]
    -unitdate : unitdate [0..*]
    -useDate : useDate [0..*]
    -useMethod : List~dmf_lexdecv~ [0..*]
    -useNote : Text [0..*]
    -isbn : Text [0..*]
    -ecole : List~dmf_lexecol~ [0..*]
    -work_mat_tech : work_mat_tech [0..*]
    -keywords : Text [0..*]
    -oeuvre_etat : Text [0..*]
    -work_dimensions : Text [0..*]
    -technique : Text [0..*]
    -categorie : Text [0..*]
    -cons_ancien_conditionnement : Text [0..1]
    -cons_nouveau_conditionnement : Text [0..1]
    -cons_option_conservation : Text [0..1]
    -marquage_existant : Text [0..*]
    -cons_preconisation : Text [0..1]
    -cons_traitement : Text [0..1]
    -valeur_assurance : valeur_assurance [0..*]
    -date_localisation : DateRange [0..1]
    -redacteur_filemalerpro : Text [0..*]
    -ref_iconographiques : Text [0..*]
    -commentaires_medias : Text [0..*]
    -boite_num : Text [1..*]
    -caisse_num : Text [0..*]
    -coordonnees_plan : Text [0..*]
    -revue_titre : Text [0..1]
    -joconde_denomination_c : joconde_denomination_c [0..*]
    -stmaur_restauration_c : stmaur_restauration_c [0..*]
    -precision_decouverte : Text [0..1]
    -appellation : Text [0..*]
    -precisions_lieu_creation : Text [0..*]
    -precisions_inscriptions : Text [0..1]
    -prix_texte : Text [0..*]
    -type_objet_smq : List~type_objet_sqm~ [0..*]
    -nom_parties : Text [0..*]
    -contexte_culturel : Text [0..1]
    -culture : Text [0..1]
    -date_accession : DateRange [0..1]
    -date_catalogage : DateRange [0..1]
    -departement : Text [0..1]
    -Etablissement : Text [0..1]
    -acq_mode : Text [0..1]
    -references_catalogage : Text [0..1]
    -secteur_geo_culturel : Text [0..1]
    -sous_categorie_de_lobjet : Text [0..1]
    -statut_de_lobjet : Text [0..1]
    -appraisal_date : DateRange [0..*]
  }
  class object_types {
    <<enumeration>>
    acq_art
    acq_archeo
    fonds
    series
    file
    item
    audio
    video
    Ensemble_complexe
    Ethnologie
    Image_dillustration
  }
  ca_objects --> object_types : type_id
  ca_objects *-- acqinfo
  ca_objects *-- avisScientifiques
  ca_objects *-- constatEtat
  ca_objects *-- dateMillesime
  ca_objects *-- date_ref_acteAcquisition
  ca_objects *-- date_ref_acteDepot
  ca_objects *-- date_ref_actefinDepot
  ca_objects *-- dimensions
  ca_objects *-- element_decoratif
  ca_objects *-- external_link
  ca_objects *-- inscription_c
  ca_objects *-- inv_registres_ssinventaire_c
  ca_objects *-- langmaterial
  ca_objects *-- objectProductionDateC
  ca_objects *-- otherNumber
  ca_objects *-- registre_c
  ca_objects *-- unitdate
  ca_objects *-- useDate
  ca_objects *-- work_mat_tech
  ca_objects *-- valeur_assurance
  ca_objects *-- joconde_denomination_c
  ca_objects *-- stmaur_restauration_c
  class acqinfo {
    <<dataType>>
    -acqinfo_line1 : acqinfo_line1
    -acqinfo_line2 : acqinfo_line2
  }
  acqinfo *-- acqinfo_line1
  class acqinfo_line1 {
    <<dataType>>
    -acqinfoDate : DateRange
  }
  acqinfo *-- acqinfo_line2
  class acqinfo_line2 {
    <<dataType>>
    -acqinfoDetail : Text
  }
  class avisScientifiques {
    <<dataType>>
    -avis_sens_c : avis_sens_c
    -commentaire_avis_c : commentaire_avis_c
    -date_avis_c : date_avis_c
    -instance_c : instance_c
  }
  avisScientifiques *-- avis_sens_c
  class avis_sens_c {
    <<dataType>>
    -avis_sens : List~avis~
  }
  avisScientifiques *-- commentaire_avis_c
  class commentaire_avis_c {
    <<dataType>>
    -commentaire_avis : Text
  }
  avisScientifiques *-- date_avis_c
  class date_avis_c {
    <<dataType>>
    -date_avis : DateRange
  }
  avisScientifiques *-- instance_c
  class instance_c {
    <<dataType>>
    -instance : List~scientifiques_1528998828~
  }
  class constatEtat {
    <<dataType>>
    -constatEtat_document_c : constatEtat_document_c
    -constat_date_c : constat_date_c
    -etatActuel : etatActuel
    -remarques_etatActuel : Text
  }
  constatEtat *-- constatEtat_document_c
  class constatEtat_document_c {
    <<dataType>>
    -constatEtat_document : Media
  }
  constatEtat *-- constat_date_c
  class constat_date_c {
    <<dataType>>
    -constat_date : DateRange
  }
  constatEtat *-- etatActuel
  class etatActuel {
    <<dataType>>
    -etat_global_c : etat_global_c
  }
  etatActuel *-- etat_global_c
  class etat_global_c {
    <<dataType>>
    -etat_global : List~etat_global~
  }
  class dateMillesime {
    <<dataType>>
    -dateMillesime_datation_c : dateMillesime_datation_c
    -dateMillesime_type_c : dateMillesime_type_c
  }
  dateMillesime *-- dateMillesime_datation_c
  class dateMillesime_datation_c {
    <<dataType>>
    -dateMillesime_datation : Text
  }
  dateMillesime *-- dateMillesime_type_c
  class dateMillesime_type_c {
    <<dataType>>
    -dateMillesime_type : List~type_millesime~
  }
  class date_ref_acteAcquisition {
    <<dataType>>
    -date_acteAquisition_c : date_acteAquisition_c
    -ref_acteAcquisition_c : ref_acteAcquisition_c
    -acq_doc_associe_c : acq_doc_associe_c
  }
  date_ref_acteAcquisition *-- date_acteAquisition_c
  class date_acteAquisition_c {
    <<dataType>>
    -date_acteAcquisition : DateRange
  }
  date_ref_acteAcquisition *-- ref_acteAcquisition_c
  class ref_acteAcquisition_c {
    <<dataType>>
    -ref_acteAcquisition : Text
  }
  date_ref_acteAcquisition *-- acq_doc_associe_c
  class acq_doc_associe_c {
    <<dataType>>
    -acq_doc_associe : File
  }
  class date_ref_acteDepot {
    <<dataType>>
    -date_acteDepot_c : date_acteDepot_c
    -ref_acteDepot_c : ref_acteDepot_c
  }
  date_ref_acteDepot *-- date_acteDepot_c
  class date_acteDepot_c {
    <<dataType>>
    -date_acteDepot : DateRange
  }
  date_ref_acteDepot *-- ref_acteDepot_c
  class ref_acteDepot_c {
    <<dataType>>
    -ref_acteDepot : Text
  }
  class date_ref_actefinDepot {
    <<dataType>>
    -date_actefinDepot_c : date_actefinDepot_c
    -ref_actefinDepot_c : ref_actefinDepot_c
  }
  date_ref_actefinDepot *-- date_actefinDepot_c
  class date_actefinDepot_c {
    <<dataType>>
    -date_actefinDepot : DateRange
  }
  date_ref_actefinDepot *-- ref_actefinDepot_c
  class ref_actefinDepot_c {
    <<dataType>>
    -ref_actefinDepot : Text
  }
  class dimensions {
    <<dataType>>
    -dimensions_height : Length
    -dimensions_width : Length
    -dimensions_length : Length
    -dimensions_depth : Length
    -circumference : Length
    -epaisseur : Length
    -dim_l1 : dim_l1
    -dim_l2 : dim_l2
    -dimensions_type : dimensions_type
  }
  dimensions *-- dim_l1
  class dim_l1 {
    <<dataType>>
    -dimensions_poids : Weight
  }
  dimensions *-- dim_l2
  class dim_l2 {
    <<dataType>>
  }
  dimensions *-- dimensions_type
  class dimensions_type {
    <<dataType>>
    -type_dimensions : Text
  }
  class element_decoratif {
    <<dataType>>
    -element_decoratif_decor_c : element_decoratif_decor_c
    -element_decoratif_precisions_c : element_decoratif_precisions_c
  }
  element_decoratif *-- element_decoratif_decor_c
  class element_decoratif_decor_c {
    <<dataType>>
    -element_decoratif_decor : Text
  }
  element_decoratif *-- element_decoratif_precisions_c
  class element_decoratif_precisions_c {
    <<dataType>>
    -element_decoratif_precisions : Text
  }
  class external_link {
    <<dataType>>
    -url_line1 : url_line1
    -url_line2 : url_line2
  }
  external_link *-- url_line1
  class url_line1 {
    <<dataType>>
    -url_source : Text
  }
  external_link *-- url_line2
  class url_line2 {
    <<dataType>>
    -url_entry : Url
  }
  class inscription_c {
    <<dataType>>
    -inscription_info_c : inscription_info_c
    -inscription_type_c : inscription_type_c
  }
  inscription_c *-- inscription_info_c
  class inscription_info_c {
    <<dataType>>
    -inscription_alphabet_c : inscription_alphabet_c
    -inscription_emplacement_c : inscription_emplacement_c
    -inscription_langue_c : inscription_langue_c
    -inscription_txt_c : inscription_txt_c
  }
  inscription_info_c *-- inscription_alphabet_c
  class inscription_alphabet_c {
    <<dataType>>
    -inscription_alphabet : Text
  }
  inscription_info_c *-- inscription_emplacement_c
  class inscription_emplacement_c {
    <<dataType>>
    -inscription_emplacement : Text
  }
  inscription_info_c *-- inscription_langue_c
  class inscription_langue_c {
    <<dataType>>
    -inscription_langue : Text
  }
  inscription_info_c *-- inscription_txt_c
  class inscription_txt_c {
    <<dataType>>
    -inscription_txt : Text
  }
  inscription_c *-- inscription_type_c
  class inscription_type_c {
    <<dataType>>
    -inscription_type : List~dmf_lexinsc~
  }
  class inv_registres_ssinventaire_c {
    <<dataType>>
    -nb_registres_annexes : Numeric
  }
  class langmaterial {
    <<dataType>>
    -langmaterialline1 : langmaterialline1
    -langmaterialline2 : langmaterialline2
  }
  langmaterial *-- langmaterialline1
  class langmaterialline1 {
    <<dataType>>
    -material : Text
  }
  langmaterial *-- langmaterialline2
  class langmaterialline2 {
    <<dataType>>
    -language : List~language_types~
  }
  class objectProductionDateC {
    <<dataType>>
    -objectProductionDate : DateRange
    -remarquesC : remarquesC
  }
  objectProductionDateC *-- remarquesC
  class remarquesC {
    <<dataType>>
    -Remarques : Text
  }
  class otherNumber {
    <<dataType>>
    -objectNo : Text
    -objectNumberType : List~other_number_type~
  }
  class registre_c {
    <<dataType>>
    -registre_nb_bien : Numeric
    -registre_ref : Text
  }
  class unitdate {
    <<dataType>>
    -date_value : DateRange
    -dates_types : List~date_types~
  }
  class useDate {
    <<dataType>>
    -useDate_date : DateRange
    -useDate_type : List~type_date~
  }
  class work_mat_tech {
    <<dataType>>
    -materiau_liste : Text
    -incertain : List~incertain~
  }
  class valeur_assurance {
    <<dataType>>
    -valeur_assu_eur : Text
    -valeur_assu_date : DateRange
    -valeur_assu_auteur : Entities
  }
  class joconde_denomination_c {
    <<dataType>>
    -joconde_denomination : List~dmf_lexdeno~
    -precisions_deno_c : precisions_deno_c
  }
  joconde_denomination_c *-- precisions_deno_c
  class precisions_deno_c {
    <<dataType>>
    -precisions_deno : Text
  }
  class stmaur_restauration_c {
    <<dataType>>
    -stmaur_restauration_date : DateRange
    -stmaur_restauration_doc : Media
    -stmaur_restauration_com_c : stmaur_restauration_com_c
  }
  stmaur_restauration_c *-- stmaur_restauration_com_c
  class stmaur_restauration_com_c {
    <<dataType>>
    -stmaur_restauration_com : Text
  }
```

## 3. `ca_occurrences`

```mermaid
classDiagram
  direction TB
  class ca_occurrences {
    -campagne_accessibilite : Text [0..1]
    -campagne_caracterisation : List [0..1]
    -campagne_champs_c : campagne_champs_c [0..1]
    -campagne_fichier : File [0..*]
    -campagne_methode_c : campagne_methode_c [0..1]
    -campagne_sci : Text [0..*]
    -conformite : List~conformite~ [0..1]
    -constatEtat : constatEtat [0..*]
    -credits_photo : Text [0..*]
    -dateMillesime : dateMillesime [0..*]
    -datePeriod : Text [0..*]
    -date_campagne_c : date_campagne_c [1..1]
    -date_validation_recolement_c : date_validation_recolement_c [1..1]
    -date_visualisation : DateRange [1..1]
    -dimensions : dimensions [0..*]
    -domaine : List~dmf_lexdomn~ [0..*]
    -done : List~recole~ [1..1]
    -expo_description : Text [0..*]
    -expo_docs_c : expo_docs_c [0..*]
    -external_link : external_link [0..*]
    -fonctions : Text [0..*]
    -identification_pb : List~pb_identification~ [0..1]
    -inscription_recolement : inscription_recolement [1..1]
    -mention_localisation : mention_localisation [0..1]
    -mention_localisation_precedent : mention_localisation_precedent [0..1]
    -numinventaire_expertise : numinventaire_expertise [0..1]
    -occurrence_media : occurrence_media [1..*]
    -presence_bien : List~presence_bien~ [0..1]
    -projet_expo : Text [1..1]
    -recol_designation_contenant : Text [0..1]
    -recol_ensemble_complexe : Text [0..*]
    -recol_numfiche_recol_prec : Text [0..1]
    -recol_objet_traiter_c : recol_objet_traiter_c [0..1]
    -recol_presence_inventaire_c : recol_presence_inventaire_c [0..1]
    -recol_presence_num_c : recol_presence_num_c [0..*]
    -recol_suite_a_id_c : recol_suite_a_id_c [0..1]
    -recol_suite_a_recol_c : recol_suite_a_recol_c [0..1]
    -recol_suite_notice_c : recol_suite_notice_c [0..1]
    -recol_suite_objet_loc_c : recol_suite_objet_loc_c [0..1]
    -recol_suite_objet_photo_c : recol_suite_objet_photo_c [0..1]
    -recol_suite_rech_c : recol_suite_rech_c [0..1]
    -recol_suites_objet_inv_c : recol_suites_objet_inv_c [0..1]
    -recol_suites_objet_marque_c : recol_suites_objet_marque_c [0..1]
    -recol_suites_plaintes_c : recol_suites_plaintes_c [0..*]
    -recolement_date : DateRange [1..1]
    -recolement_date_precedent : DateRange [0..1]
    -redacteur : Text [0..1]
    -source_type : Text [0..*]
    -statut_juridique : List~dmf_lexstat~ [0..*]
    -useMethod : List~dmf_lexdecv~ [0..*]
    -validation_notice_date : DateRange [0..1]
  }
  class occurrence_types {
    <<enumeration>>
    exhibition
    event
  }
  ca_occurrences --> occurrence_types : type_id
  ca_occurrences *-- campagne_champs_c
  ca_occurrences *-- campagne_methode_c
  ca_occurrences *-- constatEtat
  ca_occurrences *-- dateMillesime
  ca_occurrences *-- date_campagne_c
  ca_occurrences *-- date_validation_recolement_c
  ca_occurrences *-- dimensions
  ca_occurrences *-- expo_docs_c
  ca_occurrences *-- external_link
  ca_occurrences *-- inscription_recolement
  ca_occurrences *-- mention_localisation
  ca_occurrences *-- mention_localisation_precedent
  ca_occurrences *-- numinventaire_expertise
  ca_occurrences *-- occurrence_media
  ca_occurrences *-- recol_objet_traiter_c
  ca_occurrences *-- recol_presence_inventaire_c
  ca_occurrences *-- recol_presence_num_c
  ca_occurrences *-- recol_suite_a_id_c
  ca_occurrences *-- recol_suite_a_recol_c
  ca_occurrences *-- recol_suite_notice_c
  ca_occurrences *-- recol_suite_objet_loc_c
  ca_occurrences *-- recol_suite_objet_photo_c
  ca_occurrences *-- recol_suite_rech_c
  ca_occurrences *-- recol_suites_objet_inv_c
  ca_occurrences *-- recol_suites_objet_marque_c
  ca_occurrences *-- recol_suites_plaintes_c
  class ca_occurrences_exhibition {
    -exhibitionBeginDate : DateRange [0..*]
    -exhibitionEndDate : DateRange [0..*]
    -venue : venue [0..*]
  }
  ca_occurrences <|-- ca_occurrences_exhibition
  ca_occurrences_exhibition *-- venue
  class campagne_champs_c {
    <<dataType>>
    -campagne_champs_champs_c : campagne_champs_champs_c
    -campagne_champs_note_c : campagne_champs_note_c
  }
  campagne_champs_c *-- campagne_champs_champs_c
  class campagne_champs_champs_c {
    <<dataType>>
    -campagne_champs_champs : Text
  }
  campagne_champs_c *-- campagne_champs_note_c
  class campagne_champs_note_c {
    <<dataType>>
    -campagne_champs_note : Text
  }
  class campagne_methode_c {
    <<dataType>>
    -campagne_caracteristiques_c : campagne_caracteristiques_c
    -campagne_moyens_c : campagne_moyens_c
  }
  campagne_methode_c *-- campagne_caracteristiques_c
  class campagne_caracteristiques_c {
    <<dataType>>
    -campagne_caracteristiques : Text
  }
  campagne_methode_c *-- campagne_moyens_c
  class campagne_moyens_c {
    <<dataType>>
    -campagne_moyens : Text
  }
  class constatEtat {
    <<dataType>>
    -constatEtat_document_c : constatEtat_document_c
    -constat_date_c : constat_date_c
    -etatActuel : etatActuel
    -remarques_etatActuel : Text
  }
  constatEtat *-- constatEtat_document_c
  class constatEtat_document_c {
    <<dataType>>
    -constatEtat_document : Media
  }
  constatEtat *-- constat_date_c
  class constat_date_c {
    <<dataType>>
    -constat_date : DateRange
  }
  constatEtat *-- etatActuel
  class etatActuel {
    <<dataType>>
    -etat_global_c : etat_global_c
  }
  etatActuel *-- etat_global_c
  class etat_global_c {
    <<dataType>>
    -etat_global : List~etat_global~
  }
  class dateMillesime {
    <<dataType>>
    -dateMillesime_datation_c : dateMillesime_datation_c
    -dateMillesime_type_c : dateMillesime_type_c
  }
  dateMillesime *-- dateMillesime_datation_c
  class dateMillesime_datation_c {
    <<dataType>>
    -dateMillesime_datation : Text
  }
  dateMillesime *-- dateMillesime_type_c
  class dateMillesime_type_c {
    <<dataType>>
    -dateMillesime_type : List~type_millesime~
  }
  class date_campagne_c {
    <<dataType>>
    -date_campagne_debut_c : date_campagne_debut_c
    -date_campagne_fin_c : date_campagne_fin_c
  }
  date_campagne_c *-- date_campagne_debut_c
  class date_campagne_debut_c {
    <<dataType>>
    -date_campagne_debut : DateRange
  }
  date_campagne_c *-- date_campagne_fin_c
  class date_campagne_fin_c {
    <<dataType>>
    -date_campagne_fin : DateRange
  }
  class date_validation_recolement_c {
    <<dataType>>
    -date_validation_recolement_c1 : date_validation_recolement_c1
    -date_validation_recolement_c2 : date_validation_recolement_c2
  }
  date_validation_recolement_c *-- date_validation_recolement_c1
  class date_validation_recolement_c1 {
    <<dataType>>
    -date_validation_recolement_1 : DateRange
  }
  date_validation_recolement_c *-- date_validation_recolement_c2
  class date_validation_recolement_c2 {
    <<dataType>>
    -date_validation_recolement_2 : DateRange
  }
  class dimensions {
    <<dataType>>
    -dimensions_height : Length
    -dimensions_width : Length
    -dimensions_length : Length
    -dimensions_depth : Length
    -circumference : Length
    -epaisseur : Length
    -dim_l1 : dim_l1
    -dim_l2 : dim_l2
    -dimensions_type : dimensions_type
  }
  dimensions *-- dim_l1
  class dim_l1 {
    <<dataType>>
    -dimensions_poids : Weight
  }
  dimensions *-- dim_l2
  class dim_l2 {
    <<dataType>>
  }
  dimensions *-- dimensions_type
  class dimensions_type {
    <<dataType>>
    -type_dimensions : Text
  }
  class expo_docs_c {
    <<dataType>>
    -expo_docs_date_c : expo_docs_date_c
    -expo_docs_doc_c : expo_docs_doc_c
  }
  expo_docs_c *-- expo_docs_date_c
  class expo_docs_date_c {
    <<dataType>>
    -expo_docs_date : DateRange
  }
  expo_docs_c *-- expo_docs_doc_c
  class expo_docs_doc_c {
    <<dataType>>
    -expo_docs_doc : Media
  }
  class external_link {
    <<dataType>>
    -url_line1 : url_line1
    -url_line2 : url_line2
  }
  external_link *-- url_line1
  class url_line1 {
    <<dataType>>
    -url_source : Text
  }
  external_link *-- url_line2
  class url_line2 {
    <<dataType>>
    -url_entry : Url
  }
  class inscription_recolement {
    <<dataType>>
    -inscription_precisions_c : inscription_precisions_c
    -inscription_reco_c : inscription_reco_c
    -inscription_reco_marque_c : inscription_reco_marque_c
  }
  inscription_recolement *-- inscription_precisions_c
  class inscription_precisions_c {
    <<dataType>>
    -inscription_precisions : List~dmf_lexinsc~
  }
  inscription_recolement *-- inscription_reco_c
  class inscription_reco_c {
    <<dataType>>
    -inscription_reco : Text
  }
  inscription_recolement *-- inscription_reco_marque_c
  class inscription_reco_marque_c {
    <<dataType>>
    -inscription_reco_marque : List~inscriptions~
  }
  class mention_localisation {
    <<dataType>>
    -mention_localisation_date : DateRange
    -mention_localisation_loc : List~mention_localisation~
  }
  class mention_localisation_precedent {
    <<dataType>>
    -mention_localisation_prec_date : DateRange
    -mention_localisation_prec_loc : List~mention_localisation~
  }
  class numinventaire_expertise {
    <<dataType>>
    -numinventaire_commentaire_c : numinventaire_commentaire_c
    -numinventaire_marque_etiquette : List~numinventaire_marqueetiquette~
    -numinventaire_marque_objet : List~numinventaire_marqueobjet~
    -numinventaire_marque_support : List~numinventaire_marquesupport~
    -numinventaire_nonid : List~numinventaire_nonid~
  }
  numinventaire_expertise *-- numinventaire_commentaire_c
  class numinventaire_commentaire_c {
    <<dataType>>
    -numinventaire_commentaires : Text
  }
  class occurrence_media {
    <<dataType>>
    -occurrence_photo_existante : List~recolement_photo_existante~
    -occurrence_photo_marques : List~recolement_photo_marques~
    -occurrence_photo_numinventaire : List~recolement_photo_inventaire~
    -occurrence_photo_recolement : List~recolement_photo_recol~
  }
  class recol_objet_traiter_c {
    <<dataType>>
    -recol_objet_traiter : List~recolement_objet_traiter~
    -recol_objet_traiter_p : Text
    -recol_objet_traiter_suites_c : recol_objet_traiter_suites_c
  }
  recol_objet_traiter_c *-- recol_objet_traiter_suites_c
  class recol_objet_traiter_suites_c {
    <<dataType>>
    -recol_objet_traiter_suite : Text
    -recol_objet_traitersuite_dateC : recol_objet_traitersuite_dateC
  }
  recol_objet_traiter_suites_c *-- recol_objet_traitersuite_dateC
  class recol_objet_traitersuite_dateC {
    <<dataType>>
    -recol_objet_traiter_suitedate : DateRange
  }
  class recol_presence_inventaire_c {
    <<dataType>>
    -recol_presence_inventaire : List
    -recol_presence_inventaire_txt : Text
  }
  class recol_presence_num_c {
    <<dataType>>
    -recol_presence_num_comm : Text
    -recol_presence_num_presence_c : recol_presence_num_presence_c
  }
  recol_presence_num_c *-- recol_presence_num_presence_c
  class recol_presence_num_presence_c {
    <<dataType>>
    -recol_presence_num_presence : List~recol_presence_num_liste~
    -recol_presence_num_txt : Text
  }
  class recol_suite_a_id_c {
    <<dataType>>
    -recol_suite_a_id : List~recol_objet_a_id~
    -recol_suite_a_id_detail : Text
    -recol_suite_a_id_suite_c : recol_suite_a_id_suite_c
  }
  recol_suite_a_id_c *-- recol_suite_a_id_suite_c
  class recol_suite_a_id_suite_c {
    <<dataType>>
    -recol_suite_a_id_date_c : recol_suite_a_id_date_c
    -recol_suite_a_id_suite_detail : Text
  }
  recol_suite_a_id_suite_c *-- recol_suite_a_id_date_c
  class recol_suite_a_id_date_c {
    <<dataType>>
    -recol_a_recol_suite_dat : DateRange
  }
  class recol_suite_a_recol_c {
    <<dataType>>
    -recol_a_recol_suite_c : recol_a_recol_suite_c
    -recol_objet_a_recol : List~recol_objet_a_recoler~
    -recol_objet_a_recol_detail : Text
  }
  recol_suite_a_recol_c *-- recol_a_recol_suite_c
  class recol_a_recol_suite_c {
    <<dataType>>
    -recol_a_recol_suite_date_c : recol_a_recol_suite_date_c
    -recol_a_recol_suite_detail : Text
  }
  recol_a_recol_suite_c *-- recol_a_recol_suite_date_c
  class recol_a_recol_suite_date_c {
    <<dataType>>
    -recol_a_recol_suite_date : DateRange
  }
  class recol_suite_notice_c {
    <<dataType>>
    -recol_suite_notice : List~recol_notice_doc_creer~
    -recol_suite_notice_detail : Text
    -recol_suite_notice_suite_c : recol_suite_notice_suite_c
  }
  recol_suite_notice_c *-- recol_suite_notice_suite_c
  class recol_suite_notice_suite_c {
    <<dataType>>
    -recol_suite_notice_date_c : recol_suite_notice_date_c
    -recol_suite_notice_suite : Text
  }
  recol_suite_notice_suite_c *-- recol_suite_notice_date_c
  class recol_suite_notice_date_c {
    <<dataType>>
    -recol_suite_notice_date : DateRange
  }
  class recol_suite_objet_loc_c {
    <<dataType>>
    -recol_objet_loc_suite_c : recol_objet_loc_suite_c
    -recol_suite_objet_loc : List~recolement_objet_localiser~
    -recol_suite_objet_loc_p : Text
  }
  recol_suite_objet_loc_c *-- recol_objet_loc_suite_c
  class recol_objet_loc_suite_c {
    <<dataType>>
    -recol_objet_loc_suite_date_c : recol_objet_loc_suite_date_c
    -recol_objet_loc_suite_detail : Text
  }
  recol_objet_loc_suite_c *-- recol_objet_loc_suite_date_c
  class recol_objet_loc_suite_date_c {
    <<dataType>>
    -recol_objet_loc_suite_date : DateRange
  }
  class recol_suite_objet_photo_c {
    <<dataType>>
    -recol_suite_objet_photo : List~recolement_objet_photographier~
    -recol_suite_objet_photo_p : Text
    -recol_suite_photo_suite_c : recol_suite_photo_suite_c
  }
  recol_suite_objet_photo_c *-- recol_suite_photo_suite_c
  class recol_suite_photo_suite_c {
    <<dataType>>
    -recol_suite_photo_date_c : recol_suite_photo_date_c
    -recol_suite_photo_suite : Text
  }
  recol_suite_photo_suite_c *-- recol_suite_photo_date_c
  class recol_suite_photo_date_c {
    <<dataType>>
    -recol_suite_photo_date : DateRange
  }
  class recol_suite_rech_c {
    <<dataType>>
    -recol_rech_precisions : Text
    -recol_suite_rech : List~recol_suites_recherches~
    -recol_suite_rech_suivi_c : recol_suite_rech_suivi_c
  }
  recol_suite_rech_c *-- recol_suite_rech_suivi_c
  class recol_suite_rech_suivi_c {
    <<dataType>>
    -recol_suite_rech_suivi_date_c : recol_suite_rech_suivi_date_c
    -recol_suite_rech_suivi_detail : Text
  }
  recol_suite_rech_suivi_c *-- recol_suite_rech_suivi_date_c
  class recol_suite_rech_suivi_date_c {
    <<dataType>>
    -recol_suite_rech_suivi_date : DateRange
  }
  class recol_suites_objet_inv_c {
    <<dataType>>
    -recol_suites_inv_suites_c : recol_suites_inv_suites_c
    -recol_suites_objet_inv : List~recolement_objet_inventorier~
    -recol_suites_objet_inv_p : Text
  }
  recol_suites_objet_inv_c *-- recol_suites_inv_suites_c
  class recol_suites_inv_suites_c {
    <<dataType>>
    -recol_suites_inv_suites : Text
    -recol_suites_objet_inv_date_c : recol_suites_objet_inv_date_c
  }
  recol_suites_inv_suites_c *-- recol_suites_objet_inv_date_c
  class recol_suites_objet_inv_date_c {
    <<dataType>>
    -recol_suites_objet_inv_date : DateRange
  }
  class recol_suites_objet_marque_c {
    <<dataType>>
    -recol_suites_objet_m_suite_c : recol_suites_objet_m_suite_c
    -recol_suites_objet_marque : List~recolement_objet_marquer~
    -recol_suites_objet_marque_p : Text
  }
  recol_suites_objet_marque_c *-- recol_suites_objet_m_suite_c
  class recol_suites_objet_m_suite_c {
    <<dataType>>
    -recol_suite_objet_m_suite_datC : recol_suite_objet_m_suite_datC
    -recol_suites_objet_m_suite_txt : Text
  }
  recol_suites_objet_m_suite_c *-- recol_suite_objet_m_suite_datC
  class recol_suite_objet_m_suite_datC {
    <<dataType>>
    -recol_suite_objet_m_suite_date : DateRange
  }
  class recol_suites_plaintes_c {
    <<dataType>>
    -recol_suites_plaintes_date : DateRange
    -recol_suites_plaintes_doc : Media
    -recol_suites_plaintes_plainte : List~recolement_plainte_1528999142~
  }
  class venue {
    <<dataType>>
    -venue_line1 : venue_line1
    -venue_line2 : venue_line2
    -venue_line3 : venue_line3
  }
  venue *-- venue_line1
  class venue_line1 {
    <<dataType>>
    -exhibitionVenue : Text
  }
  venue *-- venue_line2
  class venue_line2 {
    <<dataType>>
    -venueDate : DateRange
  }
  venue *-- venue_line3
  class venue_line3 {
    <<dataType>>
    -venueAuthoriser : DateRange
  }
```

## 4. `ca_collections`

```mermaid
classDiagram
  direction TB
  class ca_collections {
    -accessrestrict : Text [0..1]
    -accruals : Text [0..1]
    -acqinfo : acqinfo [0..*]
    -adminbiohist : Text [0..1]
    -altformavail : Text [0..1]
    -appraisal : Text [0..*]
    -arrangement : Text [0..1]
    -bibliography : Text [0..*]
    -custohist : Text [0..1]
    -external_link : external_link [0..*]
    -internal_notes : Text [1..1]
    -langmaterial : langmaterial [0..*]
    -lcsh_terms : LCSH [0..*]
    -note : Text [0..*]
    -originalsloc : Text [0..1]
    -otherfindingaid : Text [0..1]
    -physaccessrestrict : Text [0..1]
    -relatedmaterial : Text [0..1]
    -repository : repository [0..*]
    -reproduction : Text [0..1]
    -scopecontent : Text [0..1]
    -techaccessrestrict : Text [0..1]
    -unitdate : unitdate [0..*]
    -useDate : useDate [0..*]
    -useMethod : List~dmf_lexdecv~ [0..*]
    -useNote : Text [0..*]
    -useProvisos : Text [0..*]
    -useRefNo : Text [0..*]
    -useResearcher : Text [0..*]
    -useResult : Text [0..*]
  }
  class collection_types {
    <<enumeration>>
    museum
  }
  ca_collections --> collection_types : type_id
  ca_collections *-- acqinfo
  ca_collections *-- external_link
  ca_collections *-- langmaterial
  ca_collections *-- repository
  ca_collections *-- unitdate
  ca_collections *-- useDate
  class acqinfo {
    <<dataType>>
    -acqinfo_line1 : acqinfo_line1
    -acqinfo_line2 : acqinfo_line2
  }
  acqinfo *-- acqinfo_line1
  class acqinfo_line1 {
    <<dataType>>
    -acqinfoDate : DateRange
  }
  acqinfo *-- acqinfo_line2
  class acqinfo_line2 {
    <<dataType>>
    -acqinfoDetail : Text
  }
  class external_link {
    <<dataType>>
    -url_line1 : url_line1
    -url_line2 : url_line2
  }
  external_link *-- url_line1
  class url_line1 {
    <<dataType>>
    -url_source : Text
  }
  external_link *-- url_line2
  class url_line2 {
    <<dataType>>
    -url_entry : Url
  }
  class langmaterial {
    <<dataType>>
    -langmaterialline1 : langmaterialline1
    -langmaterialline2 : langmaterialline2
  }
  langmaterial *-- langmaterialline1
  class langmaterialline1 {
    <<dataType>>
    -material : Text
  }
  langmaterial *-- langmaterialline2
  class langmaterialline2 {
    <<dataType>>
    -language : List~language_types~
  }
  class repository {
    <<dataType>>
    -repositoryline1 : repositoryline1
    -repositoryline2 : repositoryline2
  }
  repository *-- repositoryline1
  class repositoryline1 {
    <<dataType>>
    -repositoryName : Text
  }
  repository *-- repositoryline2
  class repositoryline2 {
    <<dataType>>
    -repositoryLocation : Text
  }
  class unitdate {
    <<dataType>>
    -date_value : DateRange
    -dates_types : List~date_types~
  }
  class useDate {
    <<dataType>>
    -useDate_date : DateRange
    -useDate_type : List~type_date~
  }
```

## 5. `ca_places`

```mermaid
classDiagram
  direction TB
  class ca_places {
    -external_link : external_link [0..*]
    -geonames : GeoNames [0..*]
    -georeference : Geocode [0..*]
    -internal_notes : Text [1..1]
    -placeContextInfo : placeContextInfo [0..*]
    -placeEnvironmental : List~style_types~ [0..*]
    -placeFeatureInfo : placeFeatureInfo [0..*]
    -placeNameType : List~place_name_types~ [0..*]
    -placeNote : Text [0..*]
    -placePosition : Text [0..*]
    -placeRefNoType : List~place_refno_types~ [0..*]
    -placeStatus : Text [0..*]
    -placeTypeSystem : Text [0..*]
  }
  class place_types {
    <<enumeration>>
    continent
    country
    region
    city
    neighborhood
    location
    river
    other
    site
    commune
    province
    territory
    pr__fecture
    district
    state
    department
    village
    reserve
    __le
  }
  ca_places --> place_types : type_id
  ca_places *-- external_link
  ca_places *-- placeContextInfo
  ca_places *-- placeFeatureInfo
  class external_link {
    <<dataType>>
    -url_line1 : url_line1
    -url_line2 : url_line2
  }
  external_link *-- url_line1
  class url_line1 {
    <<dataType>>
    -url_source : Text
  }
  external_link *-- url_line2
  class url_line2 {
    <<dataType>>
    -url_entry : Url
  }
  class placeContextInfo {
    <<dataType>>
    -placeContext_line1 : placeContext_line1
    -placeContext_line2 : placeContext_line2
    -placeContext_line3 : placeContext_line3
  }
  placeContextInfo *-- placeContext_line1
  class placeContext_line1 {
    <<dataType>>
    -placeContext : Text
  }
  placeContextInfo *-- placeContext_line2
  class placeContext_line2 {
    <<dataType>>
    -placeContextDate : DateRange
  }
  placeContextInfo *-- placeContext_line3
  class placeContext_line3 {
    <<dataType>>
    -placeContextLevel : Text
  }
  class placeFeatureInfo {
    <<dataType>>
    -placeFeature_line1 : placeFeature_line1
    -placeFeature_line2 : placeFeature_line2
    -placeFeature_line3 : placeFeature_line3
  }
  placeFeatureInfo *-- placeFeature_line1
  class placeFeature_line1 {
    <<dataType>>
    -placeFeature : Text
  }
  placeFeatureInfo *-- placeFeature_line2
  class placeFeature_line2 {
    <<dataType>>
    -placeFeatureDate : DateRange
  }
  placeFeatureInfo *-- placeFeature_line3
  class placeFeature_line3 {
    <<dataType>>
    -placeFeatureLevel : List~place_feature_types~
  }
```

## 6. `ca_entities`

```mermaid
classDiagram
  direction TB
  class ca_entities {
    -address : address [0..1]
    -addressType : List~address_types~ [0..*]
    -email : Text [0..*]
    -entity_pic : Media [0..*]
    -external_link : external_link [0..*]
    -peoplesCulture : Text [0..*]
    -peoplesGroup : Text [0..*]
    -peoplesLinguisticGroup : List~peoples_linguistic_types~ [0..*]
    -telephone : Text [0..*]
    -joconde_statut_auteur : List~statut_auteur~ [0..1]
  }
  class entity_types {
    <<enumeration>>
    ind
    org
    fam
    cul
  }
  ca_entities --> entity_types : type_id
  ca_entities *-- address
  ca_entities *-- external_link
  class ca_entities_org {
    -admin : Text [0..1]
    -adminhist : Text [0..1]
    -adminstructure : Text [0..1]
    -chiefofficers : Text [0..*]
    -contactName : Text [0..*]
    -functions : Text [0..1]
    -geographicalareas : Text [0..*]
    -mandate : Text [0..1]
    -orgDissolutionDate : DateRange [0..*]
    -orgFoundationDate : DateRange [0..*]
    -orgMDAcode : Text [0..*]
    -orgMainBody : Text [0..*]
    -orgSubBody : Text [0..*]
    -predecessor : Text [0..1]
  }
  ca_entities <|-- ca_entities_org
  class ca_entities_ind {
    -bioghist : Text [0..1]
    -education : Text [0..*]
    -occupation : Text [0..*]
    -otherinfo : Text [0..1]
    -personBioNote : Text [0..*]
    -personGender : List~sex_types~ [0..*]
    -personNationality : Text [0..*]
    -personOccupation : Text [0..*]
    -personSalutation : Text [0..*]
    -personSchoolStyle : List~style_types~ [0..*]
    -precision_entite : Text [0..*]
    -residences : Text [0..1]
    -vitalDates : vitalDates [0..*]
  }
  ca_entities <|-- ca_entities_ind
  ca_entities_ind *-- vitalDates
  class ca_entities_fam {
    -bioghist : Text [0..1]
    -education : Text [0..*]
    -occupation : Text [0..*]
    -otherinfo : Text [0..1]
    -residences : Text [0..1]
  }
  ca_entities <|-- ca_entities_fam
  class address {
    <<dataType>>
    -line1 : line1
    -line2 : line2
    -line3 : line3
  }
  address *-- line1
  class line1 {
    <<dataType>>
    -address1 : Text
  }
  address *-- line2
  class line2 {
    <<dataType>>
    -address2 : Text
  }
  address *-- line3
  class line3 {
    <<dataType>>
    -city : Text
    -country : Text
    -postalcode : Text
    -stateprovince : Text
  }
  class external_link {
    <<dataType>>
    -url_line1 : url_line1
    -url_line2 : url_line2
  }
  external_link *-- url_line1
  class url_line1 {
    <<dataType>>
    -url_source : Text
  }
  external_link *-- url_line2
  class url_line2 {
    <<dataType>>
    -url_entry : Url
  }
  class vitalDates {
    <<dataType>>
    -vital_line1 : vital_line1
    -vital_line2 : vital_line2
  }
  vitalDates *-- vital_line1
  class vital_line1 {
    <<dataType>>
    -birth : DateRange
    -lieu_naissance : Text
  }
  vitalDates *-- vital_line2
  class vital_line2 {
    <<dataType>>
    -death : DateRange
    -lieu_deces : Text
  }
```

## 7. `ca_loans`

```mermaid
classDiagram
  direction TB
  class ca_loans {
    -loan_authorization_date : DateRange [0..1]
    -loan_return_date : DateRange [0..1]
    -loan_renewal_date : DateRange [0..1]
    -loan_conditions : Text [0..1]
    -loan_note : Text [0..1]
    -loan_purpose : Text [0..1]
  }
  class loan_types {
    <<enumeration>>
    in
    out
  }
  ca_loans --> loan_types : type_id
  class ca_loans_in {
    -loan_in_date : DateRange [0..1]
  }
  ca_loans <|-- ca_loans_in
  class ca_loans_out {
    -loan_out_date : DateRange [0..1]
  }
  ca_loans <|-- ca_loans_out
```

## 8. `ca_object_representations`

```mermaid
classDiagram
  direction TB
  class ca_object_representations {
    -caption : Text [0..1]
    -credits_photo : Text [0..1]
  }
  class object_representation_types {
    <<enumeration>>
    front
    back
  }
  ca_object_representations --> object_representation_types : type_id
```

## 9. `ca_sets`

```mermaid
classDiagram
  direction TB
  class ca_sets {
    -set_description : Text [1..*]
    -image_illustration : Media [0..1]
  }
  class set_types {
    <<enumeration>>
    user
    public_presentation
  }
  ca_sets --> set_types : type_id
```

## 10. `ca_set_items`

```mermaid
classDiagram
  direction TB
  class ca_set_items {
    -caption : Text [0..1]
  }
```

## 11. `ca_tour_stops`

```mermaid
classDiagram
  direction TB
  class ca_tour_stops {
    -tour_stop_georeference : Geocode [0..*]
  }
  class tour_stop_types {
    <<enumeration>>
    primary
    secondary
  }
  ca_tour_stops --> tour_stop_types : type_id
```
