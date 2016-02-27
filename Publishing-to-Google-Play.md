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
* [ ] click **Reveal in Finder**
* [ ] Browse to [Google Play Developer Console](https://play.google.com/apps/publish/)
* [ ] click **BlabberTabber**
* [ ] click hamburger on top left
* [ ] click **APK**
* [ ] click **Upload new APK to Production**
* [ ] drag-and-drop `app-release.apk` from Finder
* [ ] update description (based on commit messages)
* [ ] click **Publish now to Production**
* [ ] add screenshots if necessary
* [ ] update screenshots in README.md, too

* [ ] browse to [BlabberTabber releases](https://github.com/blabbertabber/blabbertabber/releases)
* [ ] click [Draft a new release](https://github.com/blabbertabber/blabbertabber/releases/new)
* [ ] title is **0.8.*x***
* [ ] drag-and-drop `app-release.apk` from Finder
* [ ] update description (based on commit messages)

