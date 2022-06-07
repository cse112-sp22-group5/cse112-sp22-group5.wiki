# CI/CD Pipeline

![workflow diagram](https://github.com/cse112-sp22-group5/cse112-sp22-group5/blob/develop/specs/pipeline/cicd-pipeline.png)

## Local Pipeline

In order to discover errors and styling issues before doing a PR, we configured local linters (prettier and eslint) in the repository. In order to set up the linters in your local work environment, do the following steps on each branch:

1. Install npm
> - First download [nvm](https://github.com/nvm-sh/nvm#installing-and-updating) (the node version manager)
> - Then run ```nvm install-latest-npm``` to download the latest version of npm
2. Run ```npm install``` to download all dependencies

And that should be it. Now, whenever you want to commit anything, eslint and prettier should run automatically and you should see something like this each time (depending on whether you pass the checks):

![local checks](https://github.com/cse112-sp22-group5/cse112-sp22-group5/blob/develop/specs/pipeline/local-checks.png)

### How to run tests locally
1. ESLint
2. Jest (Unit Testing)
* Run `npm test [name of test file]`
3. Cypress (E2E Testing)
* Run ```npm install cypress --save-dev``` and then ```node_modules/.bin/cypress open```
4. JSDocs
5. Preview site for manual testing
6. Codacy
* Sign up for [Codacy](https://docs.codacy.com/getting-started/codacy-quickstart/) using your Github account and join cse112-sp22-group5. 
* Go to the pull request tab and check the pull request that you are working on to see what the errors are
![Screen Shot 2022-06-01 at 7 16 11 PM](https://user-images.githubusercontent.com/44111599/171534763-c4ba545f-041b-4523-8f98-fdd2e4958e5e.png)

### Bypassing linters
1. If in the event of an emergency and you NEED to get the commit onto GitHub, please run the following command:
  ```shell
  git commit --no-verify
  ```
2. This will ignore all commit hooks (including `eslint` and `prettier`), and let you commit.
3. Please please _please_ use this very sparingly. The entire point of these linters is to make sure standards are followed, so bypassing it ruins the point.

## Remote Pipeline

To make sure the code we merge into our 'develop' and 'master' branch works and is reliable and maintainable, we set up some workflows to run for different scenarios.

### Pull Request to Develop/Master Branch

Each time there is a pull request to the develop and master branch, the following checks/steps are run:

1. ESLint for linting
2. Jest for Unit Testing
3. Cypress for End-to-End testing
4. JSDocs to create documentation of our code
5. Preview site for manual testing
6. Codacy for code quality checks




