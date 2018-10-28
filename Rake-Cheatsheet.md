Run unit tests: `bundle exec rspec`

Run database migrations: `rake db:migrate`

Seed database: `rake db:seed`

Drop and recreate database (when all else fails -- only for local testing database!): 
```
rake db:drop
rake db:create
rake db:schema:load
rake db:migrate
```
Run the server: `rails server` (then hit from the browser `localhost:3000`)

Run the server on port XXXX: `rails server -p XXXX` (then hit from the browser `localhost:XXXX`)