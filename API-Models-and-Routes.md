## ProfessionalPaths
Attributes: name, title, description, contact (string)
Endpoints: /professionalpaths (return all professional paths in JSON list), create (post new professional path), update (update existing professional path by ID), (TODO) get by ID?, delete (remove existing professional path by ID)

## Interests
Attributes: name

## Fields 
Attributes: name

## Resources
Attributes: title, description, link, r_type, location
Endpoints: /resources (get all resources in JSON list), /resources/id/# (get existing resource by ID), /resources/location/{location} (get all resources for a specified location), /resources/r_type/{type} (get all resources for specified type), create (post new resource), update (update existing resource by ID), delete (remove existing resource by ID), (TODO) get by field

## Careers
Attributes: default information for each r_type, description, list of associated skills/strengths?