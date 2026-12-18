# data-repositories-list

This repository holds the list of data sources and data repositories. It is the single source of truth, and should be used by all SciLifeLab Data Centre Services aiming to provide information on data sources and data repositories 

## Template instructions

In the template file, repositories-list-template.json, you will find the following fields that you have to fill out when adding a new item to this list. 
Below you will find a list of all these fileds including a short description of the field. The actual input values for the fields are found in the template file. 

title: The full title of the item.

short_title: A title that is maximum 30 characters in length - the full title if it's under 30 characters, or an acronym/shortened version.

info_type: Type i.e. data repository, data source or data registry.

repository_type: Type of data repository i.e. controlled access, discipline-specific, institutional or general-purpose. Set N/A when info_typ is "Data source" or "Registry". 
- A controlled access-repository offers data to be made accessible to authenticated users e.g European Genome-phenome Archive. 
- A discipline-specific repository contains data related to a specific research discipline e.g.  European Nucleotide Archive.
- An institutional repository is offered by a given institution e.g. SciLifeLab Data Repository 
- A general-purpose repository accept datasets regardless of discipline or institution. e.g. Zenodo.

rdm_data_type: Data types relevant for the repository/source/registry. Set "General" for items with repository_type equal to "Institutional repository" or "General-purpose repository". (This field is only used by RDM guidelines - data type guide.)

data_type": Data types relevant for the repository/source/registry. Set "General" for items with repository_type equal to "Institutional repository" or "General-purpose repository".

study_area": Study types relevant for the repository/source/registry.

analysis_type: Analysis types relevant for the repository/source/registry.

disease_type: Disease types relevant for the repository/source/registry. Set "N/A" for none disease specific set of data.

long_description: Long description.

short_description: Short version of the long description. Limited to around 100 characters (max 105). 

search_tags: Search keywords relevant for the repository/source/registry.

images_w_background: Relative filepath to image in images_w_background folder when applicaple. 

images_no_background: Relative filepath to image in images_no_background folder when applicaple. 

image_border: True/false field. An image border can be desirable if the image has a white background, so that the edges are clear on a white website page. Set false for items without images.

url: URL for the repository/source/registry.

provider: Organisation(s) that provide the repository/source/registry. Connect with 'and' if more than one provider.

european: True/false field. State wether the repository/source/registry is european or not.

related: Related file formats and metadata standards. Set "N/A" as this is up to the RDM guidelines team to decide. (This field is only used by RDM guidelines - data type guide.)
submission_guidelines: URL to repository submission guidelines. Add help docs containing submission advice if there are no clear submission guides. This field should only be filled out when the info_type is "Data repository". 

rdlc_phase: Research data life cycle phase where repository/source/registry is relevant. Set "Share", "Reuse" when info_type is "Data repository". Set "Reuse" when info_type is "Data source" or "Registry".

topic: States under which topics on the RDM guidelines where the item should appear. (This field is only used by RDM guidelines - resources.)
- Sharing code and workflows: https://rdm-guidelines.scilifelab.se/topics/sharing-code-workflows/
- Sharing human data: https://rdm-guidelines.scilifelab.se/topics/sharing-human-data/

used_by_service: List all of the services that uses this item on their website. 

id: Used in field called related. Set "N/A" as this is up to the RDM guidelines team to decide. (This field is only used by RDM guidelines - data type guide.)

project_cohort_classification: Registry cohort classification. This field should only be filled out when the info_type is "Registry". 

registry_cohort_category: Registry cohort category. This field should only be filled out when the info_type is "Registry". 

registry_centre: Registry centre with the registry. This field should only be filled out when the info_type is "Registry". 

registry_start_year: This field should only be filled out when the info_type is "Registry". 

registry_metadata_source: This field should only be filled out when the info_type is "Registry". 

registry_metadata_url: URL for the metadata source. This field should only be filled out when the info_type is "Registry". 


## Services 

The following SciLifeLab Data Centre services are currently using this list:

- data.scilifelab.se
- SciLifeLab Open Science Monitor
- SciLifeLab Precision Medicine Portal
- SciLifeLab RDM guidelines
- Swedish Pathogens Portal