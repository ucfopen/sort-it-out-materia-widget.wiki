* [x] `yarn start` runs the MWDK
* [x] The widget uses the most recent version of the [MWDK](https://github.com/ucfopen/Materia-Widget-Dev-Kit)
* [x] `README.md` is in place, up to date, and follows the [template](https://github.com/ucfopen/materia-template-widget/blob/master/README.md)
* [x] The widget's icon is unique and all necessary sizes are included
* [x] `yarn build` creates a widget package
* [x] `package.json` contains correct description, title, license etc.
* [x] `yarn.lock` or `package-lock.json` is included an up to date in git
* [x] `install.yaml` values are correct for the widget
* [ ] `install.yaml`'s `supported_data` property matches the type of questions you want to import
* [x] The `demo.json` qset is a good example of typical use case
* [x] The `demo.json` qset exemplifies as many of the widget's features as it can
* [x] If using `AngularJS`(https://angularjs.org/), try to use the [same version used in Materia](https://github.com/ucfopen/Materia/blob/master/fuel/app/config/js.php#L11)
* [x] The `.wigt` file installs without errors
* [x] Tested in current version of Chrome
* [ ] Tested in current version of Edge
* [x] Tested in current version of Safari
* [ ] Tested in current version of Firefox
* [x] Tested in IE 11
* [ ] Tested with [ChromeVox](https://www.chromevox.com/)
* [ ] Tested with [VoiceOver](https://www.apple.com/accessibility/mac/vision/)(OSX) or [Narrator](https://support.microsoft.com/en-us/help/17173/windows-10-hear-text-read-aloud)(Windows)
* [ ] The current creator & player properly handle older versions of the qset if there are any (use unit tests to confirm this)
* [ ] `yarn test` runs tests and coverage
* [ ] The tests all pass
* [ ] If test coverage total increased, minimum values in `package.json` are updated to current coverage
* [ ] `package.json` version matches the release tag (use `yarn version` for this)
* [ ] Travis file exists and will runs tests, build, and deploys release files