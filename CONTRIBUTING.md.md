# Contribution

If you'd like to contribute to this project, please use this [guide](https://github.com/mgechev/angularjs-style-guide) of AngularJS.

## Where to ask Questions?

Questions can be asked in form of issues in  [**sr-screen loyalty-front**](https://gitlab.adeo.com/sr-screen/loyalty-front) repository.

## How to add a project to the list?

Open an issue in [**sr-screen loyalty-front**](https://gitlab.adeo.com/sr-screen/loyalty-front) Gitlab repository.

Or create a branch and send a Pull Request to the `master` branch of this repository.

## How should I name my branches
### A list of branches

| Branch | Environment | Description                  |
|:-------------|:-------------|:----------------------------------|
| master | Stage | The latest build of app |
| development | Dev | Next release |
| qa | QA | Test of next release |
| bugfix-* | Dev | Fixing bug |
| feature-* | Dev | Development of new feature |
| hotfix-* | Dev | Fixing hot bugs for master |
| refactoring-* | Dev | Refactoring code |

### Rules for branch creation
- bugfix-[num_in_jira] -  bug fixing, is based on development branch;
- feature-[num_in_jira] - new features, is based on development branch;
- hotfix-[num_in_jira] - hot fixing, is based on master branch;
- refactoring-[num_in_jira] - refactoring of features, is based on development branch;

