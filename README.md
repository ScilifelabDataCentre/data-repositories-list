# data-repositories-list

This repository holds the list of data sources and data repositories. It is the single source of truth, and should be used by all SciLifeLab Data Centre Services aiming to provide information on data sources and data repositories 

## Template instructions

In the template file, repositories-list-template.json, you will find the following fields that you have to fill out when adding a new item to this list. 
Below you will find a list of all these fileds including a short description of the field. The actual input values for the fields are found in the template file. 

title: Title.
short_title: Short version of the title when possible.
info_type: Type i.e. data repository, data source or data registry.
repository_type: Type of data repository i.e. controlled access, discipline‑specific, institutional or general-purpose. This field should only be filled out when the info_type is "Data repository". 
rdm_data_type: Data types relevant for the repository/source/registry (only used by RDM guidelines data type guide)
data_type": Data types relevant for the repository/source/registry.
study_area": Study types relevant relevant for the repository/source/registry.
analysis_type: Analysis types relevant for the repository/source/registry.
disease_type: Disease types relevant for the repository/source/registry.
long_description: Long description.
short_description: Short version of the long description.
search_tags: Search keywords associated with the repository/source/registry.
images_w_background: link to the relevant image in the folder images_w_background.
images_no_background: link to the relevant image in the folder images_no_background.
image_border: An image border can be desirable if the image has a white background, so that the edges are clear on a white website page.
url: URL for the repository/source/registry.
provider: Organisation(s) that provide the repository/source/registry.
European: State wether the repository/source/registry is european or not.
related: Related file formats and metadata standards (only used by RDM guidelines data type guide).
submission_guidelines: URL to repository submission guidelines. This field should only be filled out when the info_type is "Data repository". 
rdlc_phase: Research data life cycle phase where repository/source/registry is relevant i.e. share or reuse.
topic: States under which topics on the RDM guidelines where the resource should appear. 
used_by_service: List the services that uses this item on their website. 
id: Used in field called related (only used by RDM guidelines data type guide).
cohort_classification: Registry cohort classification. This field should only be filled out when the info_type is "Registry". 
registry_cohort_category: Registry cohort category. This field should only be filled out when the info_type is "Registry". 
registry centre: Registry centre with the registry. This field should only be filled out when the info_type is "Registry". 
start_date: This field should only be filled out when the info_type is "Registry". 
metadata_source: This field should only be filled out when the info_type is "Registry". 
metadata_url: URL for the metadata source. This field should only be filled out when the info_type is "Registry". 


## Services 

The following SciLifeLab Data Centre services are currently using this list:

- data.scilifelab.se
- SciLifeLab Open Science Monitor
- SciLifeLab Precision Medicine Portal
- SciLifeLab RDM guidelines
- Swedish Pathogens Portal