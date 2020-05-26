As Trellis is still in a pre 1.0.0 release mode, it will follow the [release-early, release often](https://en.wikipedia.org/wiki/Release_early,_release_often) model of development. The tip of development happens on the `master` branch. All new features and bug fixes should target that branch. No new features are back-ported to earlier development lines, but bug fixes may be. Earlier development lines can be found in branches such as `trellis-0.11.x`.

## JDK Version

Code must compile and run on JDK 8 as well as the currently released LTS JDK version.

## Checkstyle and Test coverage

New code _must_ pass checkstyle validation. It is also _highly_ recommended that new code have good test coverage.
It may be helpful to check [SonarQube](https://sonarcloud.io/organizations/trellis-ldp/projects?sort=-analysis_date) and/or [CoverAlls](https://coveralls.io/github/trellis-ldp/) to see where improvements can be made.

