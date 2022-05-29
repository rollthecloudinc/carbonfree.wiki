Architecture of druid admin.

sitename.net0web.com - To this end sitenames should be kept simple - card.rollthecloud.com isn't going to work. Rename to rtc. Although that is on a custom domain with dedicated resources. This really only applies to sites sharing the same code base. Sites that don't share the same code base are more flexible.

Provided site name.

Custom domain name ie. ng-druid.com, rollthecloud.com, zingurus.com, classifieds-ui.com

This would require validating ownership and/or providing instructions to change appropriate DNS records.

Deployment

Deployment to **AWS s3 + cloudfront** initially. Future alternatives: github, netify, blockchain ([diode](https://diode.io/pricing/) or [fleek](https://fleek.co/)), google, microsoft, digital ocean, etc. Also can download zip of site and deploy manually yourself to any static host of your choosing.

Dev

When **standalone** sites are created the source code needs to be hosted on repo somewhere. This will be a minimal setup starting from spearhead. Users with development capabilities will be free to modify their individual project. Options for repo github, gitlab, aws.

A hosted site can be converted to standalone but not the other way around. Once a site has its own dedicated repo it can no longer be treated as part of the shated hosting platform for the front-end experience.

Actually all sites need their own dedicated s3 folder since otherwise there would be url collisions. I wonder if one cloudfront rule could be created to capture the sitename as a subdomain and map it to a folder of the same name. Otherwise a separate cloudfront rule would be needed for each site.