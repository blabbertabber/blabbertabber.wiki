### Procedure to Publish to Google Play

* [ ] Reformat tests, src and res/
* [ ] Run tests
* [ ] in `build.gradle`, bump `versionCode`, `versionName`
* [ ] `git add -p`
* [ ] `git duet-commit -v`, commit message **Bump versionName to ...**
* [ ] `git push`
* [ ] tag with the new versionName: `git tag`
* [ ] `git push --tags`
* [ ] **Build** &rarr; **Generate Signed APK**
