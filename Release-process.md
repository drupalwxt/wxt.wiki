## Select a version number

WxT releases are numbered using a form of semantic versioning. More information can be found in https://github.com/drupalwxt/wxt/blob/8.x-2.x/VERSIONS.md.

`MAJOR.FEATURE.SPRINT`

In general, when preparing a release: increment the FEATURE when Drupal Core has a major release (ie. 8.5.x to 8.6.x) or Lightning's FEATURE number increments.

Otherwise, increment the SPRINT number.

## Create an issue on GitHub.com

Create an issue in the wxt project on GitHub.com for release tracking, title it "Release x.x.x" (where x.x.x is the selected version number). This issue should contain the checklist available at https://github.com/drupalwxt/wxt/wiki/Release-process-(issue-template) and any other related steps or information regarding preparing the release.

## Update changelog

Ensure the changelog contains an entry for the release and is updated as issues and changes are resolved (in the next steps or when committing code/changes).

## Review dependent wxt modules

1. Review contrib modules in composer.json (or in a site install; extend->update) and update as necessary.
1. If necessary, tag [wxt_library](https://github.com/drupalwxt/wxt_library) and update [wxt](https://github.com/drupalwxt/wxt)'s `composer.json` file
2. If necessary, tag [wxt_bootstrap](https://github.com/drupalwxt/wxt_bootstrap) and update [wxt](https://github.com/drupalwxt/wxt)'s `composer.json` file

All projects must be released on drupal.org (and github).

**NOTE: Changes to `composer.json` file (specifically dev dependencies and repositories) should be mentioned in the CHANGELOG.**

### Drupal.org version

Drupal.org does not currently support semantic versioning. Instead, the version number on drupal.org is `8.x-X.YZZ`, where:

- `X = MAJOR`
- `Y = FEATURE`
- `ZZ = SPRINT` (two digits - add leading zero for < 10)

## Check composer.json and Drupal.org makefiles

If the wxt dependent modules are updated, we need to reflect this in wxt `composer.json` and the CHANGELOG.

- `git clone https://github.com/drupalwxt/wxt.git`
- Confirm or update that it's using appropriate tags of [wxt_library](https://github.com/drupalwxt/wxt_library) + [wxt_bootstrap](https://github.com/drupalwxt/wxt_bootstrap) (`composer.json`)
- Run `composer install` inside the WxT project (make files will be auto updated)
- Revert the libraries section to the previous format and update version numbers if necessary
- Ensure that the `lightning` profile is in the libraries section
- Push to github.com and drupal.org repositories any changes
- Ensure Travis CI build passes
- **Bulds are broken on drupal.org, if this ever gets fixed we would need to:** Ensure the Drupal.org build passes
  - Check last updated date on https://www.drupal.org/project/wxt/releases/8.x-3.x-dev
  - If after 30mins to 1hr it has not updated, check https://www.drupal.org/project/wxt/releases (you'll have to find the 8.x-3.x-dev version) for a red box which will describe any error(s)

## Build site-wxt (automated)
- `git clone https://github.com/drupalwxt/site-wxt.git`
- `cd site-wxt`
- `make clean_site`
- Verify the build works
- Ensure Travis CI build passes
- Commit the lock file (ideally with the release number after tagging wxt)

**NOTE: In practice the lock file may need to be committed a few times prior to the full release. If there is any issues or changes required. However, it is good practice to have the release number you are working on included if you commit the lock file. Even if it is just in preparation for the release. This way we can later build with composer the specific version and it's dependencies.**

## Tag WxT

### GitHub.com

- `git tag MAJOR.FEATURE.SPRINT`
- `git push $GITHUB_REMOTE MAJOR.FEATURE.SPRINT`

### Drupal.org

- `git tag 8.x-X.YZZ` (see Versioning information above)
- `git push $DRUPAL_REMOTE 8.x-X.YZZ`

## Release

### GitHub.com

1. https://github.com/drupalwxt/wxt/tags
2. Click ... and select create release on the tag
3. Enter the version number in the *release title*
4. Copy the changelog entry for this release into the `release notes`
5. Click publish release

#### Generate tarball (automated)

1. Run the `tarball.sh` script. It takes 1 parameter, which is the Drupal.org version number for the release. i.e.: `./tarball.sh 3.011`
2. Take the generated tarball and upload onto the Github.com release (by editing your github.com tag and adding an asset)

If you get `Cannot set version in info files because yaml-cli is not in your PATH.` when running the script. You will need to perform the following (with you composer/vendor/bin location):
```
composer global require grasmash/yaml-cli
export PATH=$HOME/.config/composer/vendor/bin:$PATH
```

### Drupal.org
**These builds have been broken for awhile, this should probably be removed, unless they decide to fix d.o distribution builds.**

1. https://www.drupal.org/node/add/project-release/2619112
2. Select the tag
3. Copy/paste the following blurb into the release notes:
   ```
   <strong>CHANGELOG</strong>

   See the <a href="https://github.com/drupalwxt/wxt/blob/8.x-2.x/CHANGELOG.md">changelog.md</a> file.
   ```

## Update wxt-project (automated)

1. Update `composer.json` in https://github.com/drupalwxt/wxt-project with the new wxt release
2. Tag the wet-project repository with the release number (`MAJOR.FEATURE.SPRINT`)

## Documentation Site

Trigger a new CI build so latest json feed can be shown for https://drupalwxt.github.io (automated)

1. Go here: https://travis-ci.org/github/drupalwxt/website
2. Click “restart build”
3. After it completes, check the release is in http://drupalwxt.github.io/wxt/d8/releases/

## Update Docker (automated)

1. Find the hash for drupalwxt/site-wxt and replace it in below ($IMAGE_HASH).
`docker images -q -f reference=drupalwxt/site-wxt`
2. Tag the image: `docker tag $IMAGE_HASH drupalwxt/site-wxt:MAJOR.FEATURE.SPRINT`
3. Push the image to docker.io: `docker push drupalwxt/site-wxt:MAJOR.FEATURE.SPRINT`
4. Find the hash for site-wxt_nginx and replace it in below ($IMAGE_HASH).
`docker images -q -f reference=site-wxt_nginx`
5. Tag the image: `docker tag $IMAGE_HASH drupalwxt/site-wxt:MAJOR.FEATURE.SPRINT-nginx`
6. Push the image to docker.io: `docker push drupalwxt/site-wxt:MAJOR.FEATURE.SPRINT-nginx`

## Update Helm chart (automated)

1. Update chart version to match release tag in https://github.com/drupalwxt/helm-drupalwxt

## Update Terraform (automated)

1. Update version to match release tag in https://github.com/drupalwxt/terraform-kubernetes-drupalwxt and https://github.com/drupalwxt/terraform-containers-webapp-azure
