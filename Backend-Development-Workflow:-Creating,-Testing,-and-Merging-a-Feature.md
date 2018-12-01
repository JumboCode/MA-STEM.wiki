### Starting a new feature
When you start developing a new feature, follow these steps:
1. Pull master and ensure all tests are passing. If tests are failing on master, do not create a new branch! Go to "Issues" and create a new Issue. Under "Labels", select "Bug", and assign the issue to Caroline and Dan. 
2. Once tests on master are all passing, run the app locally and confirm that the endpoints that are supposed to work are all working. Check the README for a list of working endpoints and their expected behavior!
3. Create a feature branch off master. Your branch name should be `MASTEM[ticket#]-[featurename]`. For example, if I'm assigned Issue #1 to build a landing page, my branch name would be `MASTEM1-landingpage`. This will help the rest of the team and the JumboCode board follow our progress!
3.5. Once you have a feature branch, move the ticket you're working on from "Current Sprint" to "In Progress" on the ZenHub board.
4. Add specs to test the behavior of your new feature. Tests live in the `spec` directory, in subdirectories based on what they test. Model tests live in `spec/models`, request tests live in `spec/requests`, etc. 
5. Run the tests - they should fail at first! If they don't, you'll want to figure out why before you start developing the feature. There's likely something wrong with your tests!
6. Write the feature - depending on what it is, it will likely live within the `app` directory. If you're adding to or modifying an endpoint, you'll also probably want to add to the `config/routes.rb` file. Models live in `app/models`, controllers in `app/controllers`, etc. As you're modifying the feature, try to commit and push whenever you get something new working, and at the end of each meeting so we can see how things are going. Please make sure your commit messages are useful! If you can't fit everything you want to say about your work in the commit message, you can always add notes underneath the commit message. To edit the commit message/notes, run `git commit` instead of `git commit -m "some message"`, and add notes in the editor.
7. You'll know that your feature is done when your rspec tests are passing and you get the desired behavior when you run the app locally!

### Running tests locally
`bundle exec rspec`
Always run tests from the base MA-STEM directory! Otherwise, you'll only be testing whatever tests are in your current working directory -- if you do that, you'll usually see all tests passed and 0 examples.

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

### Opening a Pull Request
Congrats on finishing your feature! Here's what you need to do to get it merged:
1. If your feature exposes a new endpoint (route) or makes changes to an existing endpoint, modify the README file to include your route and its desired behavior. This change should be included in your pull request!
2. Pull master and make sure your branch is up to date with the current version.
3. Switch to your branch on the Github UI and click "Open a Pull Request". In your pull request, please describe the feature you've implemented, where reviewers should look for significant changes, and any technical decisions you made. Please also make sure to connect your pull request with the issue you were initially assigned!
4. Request reviews from Caroline and/or Dan so that we're notified - other members of the team are expected to review PRs as well!
5. Move the Issue from "In Progress" to "Review/QA"
6. Wait for feedback from the team. Once the PR has two approving reviews and no requested changes, if you're able to merge it into master, go for it! Feel free to reach out to Caroline/Dan/someone else on the team if you encounter any merge conflicts or want help merging your branch.

For more information on writing effective pull requests, check out this article: [Atlassian's Guide to Writing PRs](https://www.atlassian.com/blog/git/written-unwritten-guide-pull-requests) -- this has some really useful notes, and contains an example of a strong pull request that may be helpful! Ideally, when you open a pull request, the comment should contain enough documentation that someone who hasn't contributed much to the part of the project you're working on could understand the goal of the PR, what you changed, and why.

### Merging your Pull Request
1. Once your branch has been merged into master, run tests on the master branch and run the app locally to confirm that everything works as expected.
2. Delete your feature branch. Nice work!

### Reviewing Other People's Code
Reviewing code written by others is a really important skill! Part of your responsibility as a developer is to use the skills you've gained by contributing to the project to review the contributions of others, ask questions, and make sure the code that gets merged into master is clean, organized, and well-tested. 

You can rely on our continuous integration (CI) tool, Travis, to run the unit tests on the branch and display on the PR the status of builds -- if they're failing, it means the tests aren't passing. This means you don't necessarily need to pull the branch and run tests locally - focus on code changes and ensuring that the features added (described in the pull request itself and in any documentation added - i.e. in the README - as part of this pull request) align with the connected ticket and that the code changes accomplish the stated goals.
  
> A good code reviewer spends the time to try to understand the ultimate goals of the code changes, by going back to the original requirements. Is there a work item tracking this? A spec? What exactly was it asking for?
-- skip the first few bullet points, but read points 5-10, especially 6 (on reviewing tests) and 9 (on reacting to PR feedback and building shared context for the future)
[Top Ten Pull Request Review Mistakes](https://blog.scottnonnenberg.com/top-ten-pull-request-review-mistakes/)

### A Running List of Common Rails Bugs & Stuff
* Sometimes Rspec is weird and stuff that partially matches will pass tests when you don't think it should. Examples: "Couldn't find resource" == "Couldn't find resource with some location" and [June 10 2018 - June 15 2018] == [June 10 2018 - June 25 2018] in the eyes of Rspec. It's weird. Just pick examples that force it to fail when it should fail!