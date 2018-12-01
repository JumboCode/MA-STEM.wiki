![Diagram of relationships between Models](https://docs.google.com/drawings/d/e/2PACX-1vQduH1qVIa0MUE74YwbS7qVjaNA9ZRF2Z-XBdGQ8k24A0SqauGSk0ueYOfk8KuUoMCrDeKPFaIiGexx/pub?w=960&h=720)

## ProfessionalPaths
Attributes: name, title, description, contact (string)
Endpoints: /professionalpaths (return all professional paths in JSON list), create (post new professional path), update (update existing professional path by ID), (TODO) get by ID?, delete (remove existing professional path by ID)

## Interests
Attributes: name
Relationships: has_and_belongs_to_many Careers
Endpoints: get all interests

## Fields 
Attributes: name
Relationships: has_many Careers, has_many Resources
Endpoints: get all associated resources

## Resources
Attributes: title, description, link, r_type, location
Relationships: belongs_to Field
Endpoints: /resources (get all resources in JSON list), /resources/id/# (get existing resource by ID), /resources/location/{location} (get all resources for a specified location), /resources/r_type/{type} (get all resources for specified type), create (post new resource), update (update existing resource by ID), delete (remove existing resource by ID), (TODO) get by field

## Careers
Attributes: default information for each r_type, description, list of associated skills/strengths?
Relationships: belongs_to Field, has_and_belongs_to_many Interests
Endpoints: get all careers with a given interest, get a career by ID

# Intended UX Flow for Build your Path to STEM
User will land on a page with a list of all available interests (front-end sends request to /GET interests). They will select one interest, and will then see a list of all careers associated with that interest (front-end sends request to /GET career by interest). They will select one career, and will be shown the information about that Career (stored within the Career model) as well as lists of Resources belonging to the same Field as that Career sorted by r_type. 

**TODO** Decide where in the UX flow we should handle filtering by location and/or user age/education level and (based on that decision) where we want to handle that filtering (front-end or back-end). 