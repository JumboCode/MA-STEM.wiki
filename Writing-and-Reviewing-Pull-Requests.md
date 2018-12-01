# Development Process/Workflow
### Writing an Effective Pull Request
* [Atlassian's Guide to Writing PRs](https://www.atlassian.com/blog/git/written-unwritten-guide-pull-requests) -- this has some really useful notes, and contains an example of a strong pull request that may be helpful! Ideally, when you open a pull request, the comment should contain enough documentation that someone who hasn't contributed much to the part of the project you're working on could understand the goal of the PR, what you changed, and why.

### Reviewing a Pull Request
Reviewing code written by others is a really important skill! Part of your responsibility as a developer is to use the skills you've gained by contributing to the project to review the contributions of others, ask questions, and make sure the code that gets merged into master is clean, organized, and well-tested. 

You can rely on our continuous integration (CI) tool, Travis, to run the unit tests on the branch and display on the PR the status of builds -- if they're failing, it means the tests aren't passing. This means you don't necessarily need to pull the branch and run tests locally - focus on code changes and ensuring that the features added (described in the pull request itself and in any documentation added - i.e. in the README - as part of this pull request) align with the connected ticket and that the code changes accomplish the stated goals.
  
> A good code reviewer spends the time to try to understand the ultimate goals of the code changes, by going back to the original requirements. Is there a work item tracking this? A spec? What exactly was it asking for?
-- skip the first few bullet points, but read points 5-10, especially 6 (on reviewing tests) and 9 (on reacting to PR feedback and building shared context for the future)
[Top Ten Pull Request Review Mistakes](https://blog.scottnonnenberg.com/top-ten-pull-request-review-mistakes/)
