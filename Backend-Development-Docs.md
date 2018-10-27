### Running tests locally
`bundle exec rspec`

### Running the app locally
To run just the backend, `rails server`. To run the backend and frontend at the same time, you'll need to do `rails server -p 3001`, and then in a separate console, `npm start` -- the frontend will be running on `localhost:3000` and the backend on `localhost:3001`