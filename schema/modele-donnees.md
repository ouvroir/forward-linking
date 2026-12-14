# Modèle de données — dump `umontreal` (CollectiveAccess)

Généré depuis `umontreal_2026-12-08_06h30m.Tuesday.sql` : 36 tables définies dans le dump, plus 19 tables `<<external>>` référencées par clé étrangère mais absentes du dump.

Légende : `+` clé primaire, `-` colonne, `?` colonne nullable ; flèche = clé étrangère (libellé = colonne), multiplicité `0..1` si la FK est nullable.

```mermaid
classDiagram
  direction LR
  class ca_acl {
    +acl_id : int
    -group_id : int?
    -user_id : int?
    -table_num : tinyint
    -row_id : int
    -access : tinyint
    -notes : char
    -inherited_from_table_num : tinyint?
    -inherited_from_row_id : int?
    -include_representations : tinyint
  }
  class ca_application_vars {
    -vars : longtext
  }
  class ca_attribute_value_multifiles {
    +multifile_id : int
    -value_id : int
    -resource_path : text
    -media : longblob
    -media_metadata : longblob
    -media_content : longtext
    -rank : int
  }
  class ca_attribute_values {
    +value_id : int
    -element_id : smallint
    -attribute_id : int
    -item_id : int?
    -value_longtext1 : longtext?
    -value_longtext2 : longtext?
    -value_blob : longblob?
    -value_decimal1 : decimal?
    -value_decimal2 : decimal?
    -value_integer1 : int?
    -source_info : longtext
    -value_sortable : varchar?
  }
  class ca_storage_locations_x_storage_locations {
    +relation_id : int
    -location_left_id : int
    -location_right_id : int
    -type_id : smallint
    -source_info : text
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_storage_locations_x_vocabulary_terms {
    +relation_id : int
    -location_id : int
    -item_id : int
    -type_id : smallint
    -source_info : longtext
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_task_queue {
    +task_id : int
    -user_id : int?
    -row_key : char?
    -entity_key : char?
    -created_on : int
    -started_on : int?
    -completed_on : int?
    -priority : smallint
    -handler : varchar
    -parameters : longtext
    -notes : longtext?
    -error_code : smallint
  }
  class ca_tour_labels {
    +label_id : int
    -tour_id : int
    -locale_id : smallint
    -name_sort : varchar
    -name : varchar
  }
  class ca_tour_stop_labels {
    +label_id : int
    -stop_id : int
    -locale_id : smallint
    -name : varchar
    -name_sort : varchar
  }
  class ca_tour_stops {
    +stop_id : int
    -parent_id : int?
    -tour_id : int
    -type_id : int?
    -idno : varchar
    -idno_sort : varchar
    -rank : int
    -view_count : int
    -hier_left : decimal
    -hier_right : decimal
    -hier_stop_id : int
    -color : char?
    -icon : longblob
    -access : tinyint
    -status : tinyint
    -deleted : tinyint
    -idno_sort_num : bigint
  }
  class ca_tour_stops_x_collections {
    +relation_id : int
    -collection_id : int
    -stop_id : int
    -type_id : smallint
    -source_info : longtext
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_tour_stops_x_entities {
    +relation_id : int
    -entity_id : int
    -stop_id : int
    -type_id : smallint
    -source_info : longtext
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_tour_stops_x_objects {
    +relation_id : int
    -object_id : int
    -stop_id : int
    -type_id : smallint
    -source_info : longtext
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_tour_stops_x_occurrences {
    +relation_id : int
    -occurrence_id : int
    -stop_id : int
    -type_id : smallint
    -source_info : longtext
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_tour_stops_x_places {
    +relation_id : int
    -place_id : int
    -stop_id : int
    -type_id : smallint
    -source_info : longtext
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_tour_stops_x_tour_stops {
    +relation_id : int
    -stop_left_id : int
    -stop_right_id : int
    -type_id : smallint
    -source_info : text
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_tour_stops_x_vocabulary_terms {
    +relation_id : int
    -item_id : int
    -stop_id : int
    -type_id : smallint
    -source_info : longtext
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_tours {
    +tour_id : int
    -tour_code : varchar
    -type_id : int?
    -rank : int
    -color : char?
    -icon : longblob
    -access : tinyint
    -status : tinyint
    -view_count : int
    -user_id : int?
    -source_id : int?
    -source_info : longtext
  }
  class ca_unsaved_edits {
    +edit_id : int
    -edit_datetime : int
    -user_id : int?
    -table_num : tinyint
    -row_id : int
    -snapshot : longblob
  }
  class ca_user_export_downloads {
    +download_id : int
    -created_on : int
    -generated_on : int?
    -user_id : int?
    -download_type : varchar
    -metadata : longtext
    -status : varchar
    -downloaded_on : int?
    -error_code : smallint
    -export_file : longblob
  }
  class ca_user_groups {
    +group_id : int
    -parent_id : int?
    -name : varchar
    -code : varchar
    -description : text
    -user_id : int?
    -rank : smallint
    -vars : text
    -hier_left : decimal
    -hier_right : decimal
    -for_public_use : tinyint
  }
  class ca_user_notes {
    +note_id : int
    -table_num : tinyint
    -row_id : int
    -user_id : int
    -bundle_name : varchar
    -note : longtext
    -created_on : int
  }
  class ca_user_representation_annotation_labels {
    +label_id : int
    -annotation_id : int
    -locale_id : smallint
    -type_id : int?
    -name : text
    -name_sort : text
    -source_info : longtext
    -is_preferred : tinyint
  }
  class ca_user_representation_annotations {
    +annotation_id : int
    -representation_id : int
    -locale_id : smallint?
    -user_id : int?
    -type_code : varchar
    -props : longtext
    -preview : longblob
    -source_info : longtext
    -access : tinyint
    -status : tinyint
    -idno : varchar?
    -session_id : varchar?
  }
  class ca_user_representation_annotations_x_entities {
    +relation_id : int
    -annotation_id : int
    -entity_id : int
    -type_id : smallint
    -source_info : longtext
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_user_representation_annotations_x_objects {
    +relation_id : int
    -annotation_id : int
    -object_id : int
    -type_id : smallint
    -source_info : longtext
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_user_representation_annotations_x_occurrences {
    +relation_id : int
    -annotation_id : int
    -occurrence_id : int
    -type_id : smallint
    -source_info : longtext
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_user_representation_annotations_x_places {
    +relation_id : int
    -annotation_id : int
    -place_id : int
    -type_id : smallint
    -source_info : longtext
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_user_representation_annotations_x_vocabulary_terms {
    +relation_id : int
    -annotation_id : int
    -type_id : smallint
    -item_id : int
    -source_info : longtext
    -sdatetime : decimal?
    -edatetime : decimal?
    -label_left_id : int?
    -label_right_id : int?
    -rank : int
  }
  class ca_user_roles {
    +role_id : smallint
    -name : varchar
    -code : varchar
    -description : text
    -rank : smallint
    -vars : longtext
    -field_access : longtext
  }
  class ca_user_sort_items {
    +item_id : int
    -sort_id : int
    -bundle_name : varchar
    -rank : smallint
  }
  class ca_user_sorts {
    +sort_id : int
    -table_num : tinyint
    -user_id : int
    -name : varchar
    -settings : longtext
    -sort_type : char?
    -rank : smallint
    -deleted : tinyint
  }
  class ca_users {
    +user_id : int
    -user_name : varchar
    -userclass : tinyint
    -password : varchar
    -fname : varchar
    -lname : varchar
    -email : varchar
    -sms_number : varchar
    -vars : longtext
    -volatile_vars : text
    -active : tinyint
    -confirmed_on : int?
    -confirmation_key : char?
    -registered_on : int?
    -entity_id : int?
  }
  class ca_users_x_groups {
    +relation_id : int
    -user_id : int
    -group_id : int
  }
  class ca_users_x_roles {
    +relation_id : int
    -user_id : int
    -role_id : smallint
    -rank : int
  }
  class ca_watch_list {
    +watch_id : int
    -table_num : tinyint
    -row_id : int
    -user_id : int
  }
  class ca_attributes
  <<external>> ca_attributes
  class ca_collection_labels
  <<external>> ca_collection_labels
  class ca_collections
  <<external>> ca_collections
  class ca_entities
  <<external>> ca_entities
  class ca_entity_labels
  <<external>> ca_entity_labels
  class ca_list_item_labels
  <<external>> ca_list_item_labels
  class ca_list_items
  <<external>> ca_list_items
  class ca_locales
  <<external>> ca_locales
  class ca_metadata_elements
  <<external>> ca_metadata_elements
  class ca_object_labels
  <<external>> ca_object_labels
  class ca_object_representations
  <<external>> ca_object_representations
  class ca_objects
  <<external>> ca_objects
  class ca_occurrence_labels
  <<external>> ca_occurrence_labels
  class ca_occurrences
  <<external>> ca_occurrences
  class ca_place_labels
  <<external>> ca_place_labels
  class ca_places
  <<external>> ca_places
  class ca_relationship_types
  <<external>> ca_relationship_types
  class ca_storage_location_labels
  <<external>> ca_storage_location_labels
  class ca_storage_locations
  <<external>> ca_storage_locations
  ca_acl "*" --> "0..1" ca_user_groups : group_id
  ca_acl "*" --> "0..1" ca_users : user_id
  ca_attribute_values "*" --> "1" ca_attributes : attribute_id
  ca_attribute_values "*" --> "1" ca_metadata_elements : element_id
  ca_attribute_values "*" --> "0..1" ca_list_items : item_id
  ca_storage_locations_x_storage_locations "*" --> "0..1" ca_storage_location_labels : label_left_id
  ca_storage_locations_x_storage_locations "*" --> "0..1" ca_storage_location_labels : label_right_id
  ca_storage_locations_x_storage_locations "*" --> "1" ca_storage_locations : location_left_id
  ca_storage_locations_x_storage_locations "*" --> "1" ca_storage_locations : location_right_id
  ca_storage_locations_x_storage_locations "*" --> "1" ca_relationship_types : type_id
  ca_storage_locations_x_vocabulary_terms "*" --> "1" ca_list_items : item_id
  ca_storage_locations_x_vocabulary_terms "*" --> "0..1" ca_storage_location_labels : label_left_id
  ca_storage_locations_x_vocabulary_terms "*" --> "0..1" ca_list_item_labels : label_right_id
  ca_storage_locations_x_vocabulary_terms "*" --> "1" ca_storage_locations : location_id
  ca_storage_locations_x_vocabulary_terms "*" --> "1" ca_relationship_types : type_id
  ca_tour_labels "*" --> "1" ca_locales : locale_id
  ca_tour_labels "*" --> "1" ca_tours : tour_id
  ca_tour_stop_labels "*" --> "1" ca_locales : locale_id
  ca_tour_stop_labels "*" --> "1" ca_tour_stops : stop_id
  ca_tour_stops "*" --> "1" ca_tours : tour_id
  ca_tour_stops "*" --> "0..1" ca_list_items : type_id
  ca_tour_stops_x_collections "*" --> "1" ca_collections : collection_id
  ca_tour_stops_x_collections "*" --> "0..1" ca_tour_stop_labels : label_left_id
  ca_tour_stops_x_collections "*" --> "0..1" ca_collection_labels : label_right_id
  ca_tour_stops_x_collections "*" --> "1" ca_tour_stops : stop_id
  ca_tour_stops_x_collections "*" --> "1" ca_relationship_types : type_id
  ca_tour_stops_x_entities "*" --> "1" ca_entities : entity_id
  ca_tour_stops_x_entities "*" --> "0..1" ca_tour_stop_labels : label_left_id
  ca_tour_stops_x_entities "*" --> "0..1" ca_entity_labels : label_right_id
  ca_tour_stops_x_entities "*" --> "1" ca_tour_stops : stop_id
  ca_tour_stops_x_entities "*" --> "1" ca_relationship_types : type_id
  ca_tour_stops_x_objects "*" --> "0..1" ca_tour_stop_labels : label_left_id
  ca_tour_stops_x_objects "*" --> "0..1" ca_object_labels : label_right_id
  ca_tour_stops_x_objects "*" --> "1" ca_objects : object_id
  ca_tour_stops_x_objects "*" --> "1" ca_tour_stops : stop_id
  ca_tour_stops_x_objects "*" --> "1" ca_relationship_types : type_id
  ca_tour_stops_x_occurrences "*" --> "0..1" ca_tour_stop_labels : label_left_id
  ca_tour_stops_x_occurrences "*" --> "0..1" ca_occurrence_labels : label_right_id
  ca_tour_stops_x_occurrences "*" --> "1" ca_occurrences : occurrence_id
  ca_tour_stops_x_occurrences "*" --> "1" ca_tour_stops : stop_id
  ca_tour_stops_x_occurrences "*" --> "1" ca_relationship_types : type_id
  ca_tour_stops_x_places "*" --> "0..1" ca_tour_stop_labels : label_left_id
  ca_tour_stops_x_places "*" --> "0..1" ca_place_labels : label_right_id
  ca_tour_stops_x_places "*" --> "1" ca_places : place_id
  ca_tour_stops_x_places "*" --> "1" ca_tour_stops : stop_id
  ca_tour_stops_x_places "*" --> "1" ca_relationship_types : type_id
  ca_tour_stops_x_tour_stops "*" --> "0..1" ca_tour_stop_labels : label_left_id
  ca_tour_stops_x_tour_stops "*" --> "0..1" ca_tour_stop_labels : label_right_id
  ca_tour_stops_x_tour_stops "*" --> "1" ca_tour_stops : stop_left_id
  ca_tour_stops_x_tour_stops "*" --> "1" ca_tour_stops : stop_right_id
  ca_tour_stops_x_tour_stops "*" --> "1" ca_relationship_types : type_id
  ca_tour_stops_x_vocabulary_terms "*" --> "1" ca_list_items : item_id
  ca_tour_stops_x_vocabulary_terms "*" --> "0..1" ca_tour_stop_labels : label_left_id
  ca_tour_stops_x_vocabulary_terms "*" --> "0..1" ca_list_item_labels : label_right_id
  ca_tour_stops_x_vocabulary_terms "*" --> "1" ca_tour_stops : stop_id
  ca_tour_stops_x_vocabulary_terms "*" --> "1" ca_relationship_types : type_id
  ca_tours "*" --> "0..1" ca_list_items : source_id
  ca_tours "*" --> "0..1" ca_users : user_id
  ca_user_export_downloads "*" --> "0..1" ca_users : user_id
  ca_user_groups "*" --> "0..1" ca_user_groups : parent_id
  ca_user_notes "*" --> "1" ca_users : user_id
  ca_user_representation_annotation_labels "*" --> "1" ca_user_representation_annotations : annotation_id
  ca_user_representation_annotation_labels "*" --> "1" ca_locales : locale_id
  ca_user_representation_annotation_labels "*" --> "0..1" ca_list_items : type_id
  ca_user_representation_annotations "*" --> "0..1" ca_locales : locale_id
  ca_user_representation_annotations "*" --> "1" ca_object_representations : representation_id
  ca_user_representation_annotations "*" --> "0..1" ca_users : user_id
  ca_user_representation_annotations_x_entities "*" --> "1" ca_user_representation_annotations : annotation_id
  ca_user_representation_annotations_x_entities "*" --> "1" ca_entities : entity_id
  ca_user_representation_annotations_x_entities "*" --> "0..1" ca_user_representation_annotation_labels : label_left_id
  ca_user_representation_annotations_x_entities "*" --> "0..1" ca_entity_labels : label_right_id
  ca_user_representation_annotations_x_entities "*" --> "1" ca_relationship_types : type_id
  ca_user_representation_annotations_x_objects "*" --> "1" ca_user_representation_annotations : annotation_id
  ca_user_representation_annotations_x_objects "*" --> "0..1" ca_user_representation_annotation_labels : label_left_id
  ca_user_representation_annotations_x_objects "*" --> "0..1" ca_object_labels : label_right_id
  ca_user_representation_annotations_x_objects "*" --> "1" ca_objects : object_id
  ca_user_representation_annotations_x_objects "*" --> "1" ca_relationship_types : type_id
  ca_user_representation_annotations_x_occurrences "*" --> "1" ca_user_representation_annotations : annotation_id
  ca_user_representation_annotations_x_occurrences "*" --> "0..1" ca_user_representation_annotation_labels : label_left_id
  ca_user_representation_annotations_x_occurrences "*" --> "0..1" ca_occurrence_labels : label_right_id
  ca_user_representation_annotations_x_occurrences "*" --> "1" ca_occurrences : occurrence_id
  ca_user_representation_annotations_x_occurrences "*" --> "1" ca_relationship_types : type_id
  ca_user_representation_annotations_x_places "*" --> "1" ca_user_representation_annotations : annotation_id
  ca_user_representation_annotations_x_places "*" --> "0..1" ca_user_representation_annotation_labels : label_left_id
  ca_user_representation_annotations_x_places "*" --> "0..1" ca_place_labels : label_right_id
  ca_user_representation_annotations_x_places "*" --> "1" ca_places : place_id
  ca_user_representation_annotations_x_places "*" --> "1" ca_relationship_types : type_id
  ca_user_representation_annotations_x_vocabulary_terms "*" --> "1" ca_user_representation_annotations : annotation_id
  ca_user_representation_annotations_x_vocabulary_terms "*" --> "1" ca_list_items : item_id
  ca_user_representation_annotations_x_vocabulary_terms "*" --> "0..1" ca_user_representation_annotation_labels : label_left_id
  ca_user_representation_annotations_x_vocabulary_terms "*" --> "0..1" ca_list_item_labels : label_right_id
  ca_user_representation_annotations_x_vocabulary_terms "*" --> "1" ca_relationship_types : type_id
  ca_user_sort_items "*" --> "1" ca_user_sorts : sort_id
  ca_user_sorts "*" --> "1" ca_users : user_id
  ca_users "*" --> "0..1" ca_entities : entity_id
  ca_users_x_groups "*" --> "1" ca_user_groups : group_id
  ca_users_x_groups "*" --> "1" ca_users : user_id
  ca_users_x_roles "*" --> "1" ca_user_roles : role_id
  ca_users_x_roles "*" --> "1" ca_users : user_id
  ca_watch_list "*" --> "1" ca_users : user_id
```
