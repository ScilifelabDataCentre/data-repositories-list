# List of data repositories, data sources and registries

This repository holds the list of data sources and data repositories. It is the single source of truth related to lists of these items. It should be used by all SciLifeLab Data Centre Services aiming to provide information on data sources and data repositories, and no other lists should be created. Any queries, questions, or requests should be listed as issues in this repository. 

## Adding/editing list entries

Use the information below to understand what each variable name means, and what the values within them should be. The [template file](repositories-list-template.json) should be used to add new entries to the [list](repositories-sources-list.json), existing entries can be edited within the [list itself](repositories-sources-list.json).

**title**: The full title of the item.

**short_title**: A title that is maximum 30 characters in length (including spaces). Use the full title if it's under 30 characters, or an acronym/shortened version.

**info_type**: What type of item it is i.e. Data Repository (can deposit and download data), Data Source (can just download data) or Registry (a recognised registry of data). Only one type is permitted, it cannot be a list.

**repository_type**: The type of data repository i.e. controlled access, discipline-specific, institutional, or general-purpose. Set "N/A" when info_type is "Data source" or "Registry". Only one type is permitted, if more than one applies, select the label in accordance with the order in the below list (e.g. a repository offered by an institution for any kind of data would be an institutional repository):

- A controlled access-repository offers data to be made accessible to authenticated users e.g. European Genome-phenome Archive. 
- A discipline-specific repository contains data related to a specific research discipline e.g. European Nucleotide Archive.
- An institutional repository is offered by a given institution e.g. SciLifeLab Data Repository. 
- A general-purpose repository accept datasets regardless of discipline or institution. e.g. Zenodo.

**rdm_data_type**: Data types relevant for the repository/source/registry. Use only the options available in the template's list. Set "N/A" for items with repository_type equal to "Institutional repository" or "General-purpose repository". This field is only used by RDM guidelines - data type guide.

**data_type**: Data types relevant for the repository/source/registry. Use only the options available in the template's list. Set "General" for items with repository_type equal to "Institutional repository" or "General-purpose repository".

**study_area**: Study area relevant for the repository/source/registry. Use only the options available in the template's list. 

**analysis_type**: Analysis types relevant for the repository/source/registry. Use only the options available in the template's list. 

**disease_type**: Disease types relevant for the repository/source/registry. Set "N/A" for repositories/sources/registries that are not specific for disease-related data.

**long_description**: A full desciption with no character limit.

**short_description**: Short version of the long description. Limited to around 100 characters (max 105). 

**search_tags**: Search keywords relevant for the repository/source/registry.

**images_w_background**: Relative filepath to image in images_w_background folder. Only needed where it is used by a sevices that requires an image with a background. This field is currently only used by Data Services Portal and Pathogens Portal.

**images_no_background**: Relative filepath to image in images_w_background folder. Only needed where it is used by a sevices that requires an image with a background. This field is currently only used by Precision Medicine Portal.

**image_border**: True/false field. An image border can be desirable if the image has a white background, so that the edges are clear on a white website page. Set false for items without images or without background.

**url**: URL for the repository/source/registry.

**provider**: Organisation(s) that provide the repository/source/registry. Connect with 'and' if more than one provider.

**european**: True/false field. State whether the repository/source/registry is european or not. Set true if from a european country (including UK), or if referencing only the European arm of something (e.g. PDBe).

**related**: Related file formats and metadata standards. Set "N/A" as this is up to the RDM guidelines team to decide and they can set during PR review. This field is only used by RDM guidelines - data type guide.

**submission_guidelines**: URL to repository submission guidelines. Add help docs containing submission advice if there are no clear submission guides. This field should only be filled out when the info_type is "Data repository", set N/A if other info_type. 

**rdlc_phase**: Research data life cycle phase where repository/source/registry is relevant. Set "Share", "Reuse" when info_type is "Data repository". Set "Reuse" when info_type is "Data source" or "Registry".

**topic**: States under which topics on the RDM guidelines where the item should appear. This field is currently only used by RDM guidelines - resources.
- Sharing code and workflows: https://rdm-guidelines.scilifelab.se/topics/sharing-code-workflows/
- Sharing human data: https://rdm-guidelines.scilifelab.se/topics/sharing-human-data/

**used_by_service**: List all of the services that use this item on their website. Use only values within the template. 

**id**: Used in field called related. Set "N/A" as this is up to the RDM guidelines team to decide, and they will set it upon PR review. This field is only used by RDM guidelines - data type guide.

**project_cohort_classification**: Registry cohort classification. This field should only be filled out when the info_type is "Registry", set N/A if other info_type.

**registry_cohort_category**: Registry cohort category. This field should only be filled out when the info_type is "Registry", set N/A if other info_type. 

**registry_centre**: Registry centre with the registry. This field should only be filled out when the info_type is "Registry", set N/A if other info_type.  

**registry_start_year**: Clinical registry start year. This field should only be filled out when the info_type is "Registry", set N/A if other info_type.  

**registry_metadata_source**: Source of registry or SND metadata for registries / research cohorts respectively. This field should only be filled out when the info_type is "Registry", set N/A if other info_type. 

**registry_metadata_url**: URL for the metadata source. This field should only be filled out when the info_type is "Registry", set N/A if other info_type. 


## Services using this list

The following SciLifeLab Data Centre services are currently using this list:

- SciLifeLab Data Services Portal
- SciLifeLab Open Science Monitor
- SciLifeLab Precision Medicine Portal
- SciLifeLab RDM guidelines
- Swedish Pathogens Portal