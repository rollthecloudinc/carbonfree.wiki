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

# Hosts

These are the hosts for the static websites.

## Github Pages

Github pages does not *easily support dynamic pages that don't physically exist falling back to an index. therefore, only sites that don't require fallback URLs can be hosted using Github pages.

## Azure Static Web App

Azure static web app has many additional features including fallbacks using redirects. Also the option to use CDNs to replicate static states across the world for quicker access to users in specific regions and limiting energy flow.

## AWS

AWS is not very sustainable at the moment. Therefore, this is a low priority at the moment. The build directory can always be manually or programmatically copied to AWS s3 or ec2 instance. Although this is not the favored hosting approach nor will be part of MVP.

## Cloudflare

Cloudflare will not be immediately supported but will following the MVP. Although the build directory can always be manually wired up with cloudflare.

# APIs

Additional APIs critical to druid.

## Vertigo

Vertigo is the primary serverless management API for druids. Vertigo is is used to authenticate and authorize writes to repos from the druid dashboard. For example, restricted those that have write access for panel pages inside a particular site. Vertigo will also be leveraged for provisioning new druids and automating updates. 

# Domains

Donors will be able to choose from a variety of domains including providing their own although custom domains will not be part of the MVP.

Examples:
* siteName.druidcloud.org
* siteName.druidcloud.net
* sitename.druidapps.com
* siteName.druidcloud.shop
* siteName.druidcloud.store
* ...

Donors will also be provided with a dev environment to test changes before promotion to production.

* siteName.druidcloud.dev

# Onboarding

This section will describe the onboarding process for new donors.
