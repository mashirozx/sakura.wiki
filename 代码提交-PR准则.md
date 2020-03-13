### 如何发布新版本
`master`分支受到保护，且只能从`dev`分支合并PR。每次将PR合并到此处，我们都会从`master`分支发布新版本。

### 如何提交代码
我们不应该直接提交给`dev`分支，而应该派生一个新分支，并将更改提交到这个新分支。 当达到这个新分支的目的（新功能或错误修复）时，我们可以向`dev`分支创建PR。

请遵循代码提交信息准则：[Angular guidelines](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#-git-commit-guidelines)。