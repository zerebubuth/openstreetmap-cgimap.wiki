# Preparing a new release

* Create a new branch

`git checkout -b patch/issue_1234`

* Do the necessary code changes

* Build and run unit tests

```
make V=0 -j7
make check
```

* Commit changes

* Upload branch

`git push origin patch/issue_1234`



* Tag the new version 

Example:

`git tag v0.7.3 7f2183570f293e2f0bcc919036a9f91484ac633b`

* Upload tag to GitHub

`git push origin v0.7.4`
