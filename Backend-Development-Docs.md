## Starting a new feature
When you start developing a new feature, follow these steps:
1. Pull master and ensure all tests are passing. If tests are failing on master, do not create a new branch! Go to "Issues" and create a new Issue. Under "Labels", select "Bug", and assign the issue to Caroline and Dan. 
2. Once tests on master are all passing, run the app locally and confirm that the endpoints that are supposed to work are all working. Check the README for a list of working endpoints and their expected behavior!

### Running tests locally
`bundle exec rspec`

### Running the app locally
To run just the backend, `rails server`. To run the backend and frontend at the same time, you'll need to do `rails server -p 3001`, and then in a separate console, `npm start` -- the frontend will be running on `localhost:3000` and the backend on `localhost:3001`

In order to get any meaningful feedback about whether an endpoint is working as expected, you'll need to seed the database with some dummy data. To do this, open `db/seeds.rb`, and create new objects of whatever model you're trying to test. So, to test the resources endpoint, you'll want to create a new Resource, and assign all relevant attributes:

```
var_name = Resource.create (
    title:"something", 
    location: "something", 
    r_type: "something", 
    link: "something"
)
``` 