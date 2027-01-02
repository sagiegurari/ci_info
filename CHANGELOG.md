## CHANGELOG

### v0.14.18 (2027-01-02)

* Add support for Acquia
* Add support for Continua CI
* Add support for Nx Cloud
* Add support for Platform.sh
* Add PR detection for Agola, Appcircle, AWS CodeBuild, Bamboo, Codefresh and Flow CI
* Fix PR detection for Screwdriver and Vela
* Add branch name detection for Buildkite, Drone, GitHub Actions and Vercel
* Add generic CI detection via BUILD_ID, CI_APP_ID, CI_BUILD_ID, CI_BUILD_NUMBER and CI_NAME
* Support disabling CI detection via CI=false

### v0.14.17 (2026-12-31)

* Add support for Alpic
* Add support for Capawesome Cloud
* Add support for Cloudflare Pages
* Add support for Cloudflare Workers
* Add support for Expo Application Services
* Add support for ReleaseHub
* Add support for RWX

### v0.14.16 (2026-12-28)

* Maintenance - Upgrade dependencies

### v0.14.15 (2025-11-01)

* Add iter feature to enable Vendor enum iteration #21 (thanks @ivan23kor)

### v0.14.14 (2023-12-15)

* Add support for Earthly
* Add support for Gitea Actions
* Remove Solano

### v0.14.13 (2023-10-07)

* Remove shippable

### v0.14.12 (2023-10-04)

* Improve azure pipelines support

### v0.14.11 (2023-08-10)

* Add support for vercel PR detection

### v0.14.10 (2023-02-14)

* Add support for Vela
* Add support for Agola
* Add support for Harness CI

### v0.14.9 (2022-11-26)

* Improve support for vercel detection.

### v0.14.8 (2022-11-14)

* Add improved support for vercel detection.
* Add support for Google cloud build.
* Add support for Gerrit code review.

### v0.14.7 (2022-11-01)

* Add support for Prow.

### v0.14.6 (2022-09-11)

* Add support for Xcode Cloud.
* Add support for Xcode Server.
* Add support for Codemagic.

### v0.14.5 (2022-04-22)

* Upgrade envmnt

### v0.14.4 (2022-01-21)

* Add support for Woodpecker CI.

### v0.14.3 (2021-09-13)

* Upgrade fsio

### v0.14.2 (2021-05-20)

* Add support for codefresh.
* Add support for appcircle.
* Add support for Flow CI.
* Add support for Layer CI.

### v0.14.1 (2021-03-09)

* Upgrade envmnt dependency

### v0.14.0 (2021-01-14)

* Return serde support #19

### v0.13.2 (2020-12-24)

* Added support for JenkinsX CI.

### v0.13.1 (2020-12-05)

* Added support for SourceHut CI.

### v0.13.0 (2020-11-26)

* Remove serde support.

### v0.12.0 (2020-11-26)

* Rebrand 'zeit now' to vercel.

### v0.11.0 (2020-09-22)

* Use non_exhaustive for Vendor enum #17

### v0.10.2 (2020-07-03)

* Add App Center support.

### v0.10.1 (2020-04-29)

* Add screwdriver support.

### v0.10.0 (2020-03-27)

* Gitlab: Add pr detection #13 (thanks @mathstuf)
* Ability to manually mock CI info via new mock_ci function #12
* gitignore target directory if it is a symlink #14 (thanks @mathstuf)

### v0.9.2 (2020-02-14)

* Update Netlify detection to use NETLIFY environment variable.

### v0.9.0 (2019-12-08)

* Added branch name support #11

### v0.8.1 (2019-09-29)

* Added support for GitHub Actions, Heroku, Renderer and Now

### v0.8.0 (2019-08-13)

* Added support for Nevercode

### v0.5.0 (2019-05-08)

* Use envmnt library for environment variables support

### v0.4.0 (2019-03-13)

* Added pr flag and vendor name

### v0.3.0 (2018-12-10)

* Added optional serde support

### v0.1.0 (2017-10-10)

* Initial release
