## Procedure to Release New Version of BlabberTabber

1. Make sure code is formatted and bug-free
  * [ ] reformat tests, src and res/
  * [ ] run tests
1. Update screenshots
  * [ ] take screenshots from an emulated Nexus 6
  * [ ] shrink a version 16% (Apple Preview can do it)
  * [ ] add 16%-version to this issue, grab URI
  * [ ] update README.md with URI
1. Bump versions:
  * [ ] in `build.gradle`, bump `versionCode`, `versionName`
  * [ ] `git add -p`
  * [ ] `git duet-commit -v`, commit message **Bump versionName to ...**
  * [ ] `git push`
  * [ ] tag with the new versionName: `git tag` x.x.x
  * [ ] `git push --tags`
1. Build Signed APK
  * [ ] **Build** &rarr; **Generate Signed APK**
  * [ ] click **Reveal in Finder**
1. Publish to Google Play
  * [ ] browse to [Google Play Developer Console](https://play.google.com/apps/publish/)
  * [ ] click **BlabberTabber**
  * [ ] update screenshots if necessary
1. Publish signed APK
  * [ ] click hamburger on top left
  * [ ] click **APK**
  * [ ] click **Upload new APK to Production**
  * [ ] drag-and-drop `app-release.apk` from Finder
  * [ ] update description (based on commit messages)
  * [ ] click **Publish now to Production**
1. Update releases on GitHub
  * [ ] browse to [BlabberTabber releases](https://github.com/blabbertabber/blabbertabber/releases)
  * [ ] click [Draft a new release](https://github.com/blabbertabber/blabbertabber/releases/new)
  * [ ] title is **0.8.*x***
  * [ ] drag-and-drop `app-release.apk` from Finder
* [ ] update description (based on commit messages)

