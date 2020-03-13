[中文版](https://github.com/mashirozx/Sakura/wiki/%E4%BB%A3%E7%A0%81%E6%8F%90%E4%BA%A4-PR%E5%87%86%E5%88%99)

### How we make a release
The `master` branch is protected, pull requests should only be merged from `dev` branch and we release a new version from `master` branch every time a pull request be merged here.

### How to commit codes
We should not commit to `dev` branch directly, instead we should fork a new branch, and commit changes to this new branch. When the aim of this new branch (new feature or bug fix) is achieved, we can create a pull request to the `dev` branch.

Please follow the git commit message guidelines: [Angular guidelines](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#-git-commit-guidelines).