## Models
#### Resource
Attributes: `title`, `location`, `r_type`, `description`, `link`

Methods: none yet! Currently just validates the presence of the required fields

Tests: `/spec/models/resource_spec.rb`

#### Professionalpath
Attributes: `name`, `title`, `description`, `contact`

Methods: none yet! Currently just validates the presence of the required fields

Tests: `/spec/models/professionalpaths_spec.rb`

## Controllers
#### Resource
Controller: `/app/controllers/resources_controller.rb`
#### Professional Path
Controller: `/app/controllers/professionalpath_controller.rb`

Tests: Because this is an API-only Rails application, instead of having controller tests, we have request tests. Request tests test the result of hitting the specified endpoint. Endpoints are defined in `config/routes.rb`, and should invoke methods from the Resources controller and ProfessionalPaths controller. Tests may be found in `/spec/requests/resources_spec.rb` and `/spec/requests/professionalpaths_spec.rb`