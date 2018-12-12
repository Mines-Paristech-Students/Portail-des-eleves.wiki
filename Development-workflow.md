## Creating a new feature
When starting on a new feature for this app, first checkout and pull prod to be up to date.
Then create your feature branch named `YOUR_NAME/FEATURE_NAME`, try to stick to a single `YOUR_NAME` to easily identify which branches belong to whom. Convention will be all snake_case for branch names

As an example I would run

```
git checkout -b florian/my_awesome_feature_number_1
```

You can work on it, do not hesitate to commit frequently. It's best practice in this first step.

## Testing your branch
You've worked on your branche, the app looks good locally and you want to go further in the process. Have you written unit tests ? Have you run tests locally using `python manage.py test` ?

When you're confident with your work, you will want to push your branch.
Before doing so, please (really please do it) rebase your branch on master to squash and rewrite commits correctly.

It's very straightforward, when your branch is checked out, just run
```
git rebase -i master
```

You will be inside a vim editor with the list of all the commits you've made. You can pick, reword, or fix (squash) any commit to make the commit history look nicer. Aggregate commits by topic so that it makes sense, remove all the `Bugfix try number 2` you may have and so on. The idea is that a PR in the end should contain only a few commit and each commit should represent something.

All done ? Your code still work locally ? Then go forward and push your branch.
This will trigger a pipeline in gitlab (if you're not already invited please ping Alexandre or Florian in the slack channel), a few tests will be run to make sure that things will work correctly. Then on the pipeline there will be a button to merge to staging in one-click (not done yet). 

Once the process will be in place, this button will merge your code on the staging branch and will deploy it to a remote server for you to try it in real condition.

## Going to prod

Now you're very confident, what you've worked on is amazing so you create a pull request. This will automatically send a message in slack for someone to review you. Anyone (other than you) can approve the pull request and one approval mean that you can merge your branch to prod.
Yet please wait enough time for anyone else interested in your work to give you feedback. This part means that you can approve someone PR and you need to be cautious when doing so.

Merge your branch to prod, this will also trigger a pipeline on gitlab, if all the tests are successful you will have the ability to deploy the latest version to the production server (not done yet). This will be a one click and you will see directly your changes on the real website.