# Repositories

Each druid will have the following repositories.

## Site

* template: siteName

The site contains the source code for the druid. This will be a clone of spearhead to start. In the future it could become a angular build followed by druid schema install.

## Build

* template: siteName-build

The build contains the most recent dev and master static site build. The build is generated through Github actions inside the site repo and files inside dist/spear are pushed to this repo.

## Objects

* template: siteName-objects

The objects contains donor uploaded entity files and small media like images. During the build process this repo is copied into projects/spear/src/assets/objects making the user uploaded data easily available on the website.