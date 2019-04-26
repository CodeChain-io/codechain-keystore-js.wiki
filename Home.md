# How to deploy

1. Bump the version(version is in the package.json)
    * Compatible with the previous version : increase the minor version
    * Not compatible with the previous version : increase the major version
1. Make a tag
1. Push to GitHub
1. yarn build(we only deploy built js files)
1. yarn publish
1. See https://www.npmjs.com/package/codechain-keystore


Caution!
* If you publish new version, npm or yarn set the version as `latest` tag.
* If you published an old version with patch, you should change `latest` tag.