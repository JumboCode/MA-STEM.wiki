Run unit tests: `bundle exec rspec`

### Database Commands
Run database migrations: `rake db:migrate`
Database migrations make changes to the database schema, which you can see in `db/schema.rb`. No one should ever be editing the schema file directly. Instead, generate a migration (here's some helpful documentation!)[https://guides.rubyonrails.org/active_record_migrations.html#creating-a-migration] to make the required change. You might need to generate and run a database migration if you've made changes to the representation of data -- usually, by adding/removing/renaming attributes of the model, which correspond to columns in the database table for that model. Creating a migration means everyone can make the same changes to their local database - this is important for local testing.


Seed database: `rake db:seed`
Seeding the database populates your local testing database with the data from the `db/seeds.rb` file. If you want to test whether an endpoint returns something, for example, you'll want to have dummy data in the seeds file for it to return! Instructions for adding dummy data can be found in the wiki for backend development. Once you've added data to the `seeds.rb` file, use this command to populate the database with this fake data. You only need to do this if you've added something to the seeds file.

Drop and recreate database (when all else fails!)
*update 11/8/18: you can rebuild the database using Mohsin's script: `./bin/dev/redo_db.sh`*
```
rake db:drop
rake db:create
rake db:schema:load
rake db:migrate
```
If tests are failing for you locally and are passing on someone else's machine, and you've already run migrations, you can try rebuilding the database. To rebuild the database, you'll first drop all tables (basically delete everything in the database), create a new database, load the schema from `db/schema.rb`, and run all migrations. 

This is okay because you're working with a local testing database, which you can easily repopulate with the same fake data by seeding the database -- which you'll likely want to do after you've rebuilt the database! You wouldn't do this on a production database, because dropping the tables would delete all your production data. 

Our production database will live on heroku, and you won't have permissions to drop that one, so don't worry about accidentally deleting anything important -- this is just something to keep in mind for future development roles! Rebuilding a database is typically okay only in testing/development environments.


### Running the app
Run the server: `rails server` (then hit from the browser `localhost:3000`)

Run the server on port XXXX: `rails server -p XXXX` (then hit from the browser `localhost:XXXX`)