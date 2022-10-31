# Repository 

## Initialization

1. Create source code repository from spearhead template repository.
1. Create new branch dev
1. Create dev objects repository from spearhead-objects template repository.
1. Create new dev branch
1. Create prod objects repository from spearhead-objects-prod template repository
1. Create build repository
1. Create new dev branch

## Variables

### Environment

environments:
* dev
* prod

| Name  | Value |
| ------------- | ------------- |
| ENVIRONMENT_NAME  | dev or prod  |
| OBJECTS_REPO  | owner/repo |
| TARGET_BRANCH | master or dev |

### Repository

Global repository environment variables.

| Name  | Value |
| ------------- | ------------- |
| DESTINATION_REPO  | repository (no owner) – implicit to rtc at the moment. Will need to make more flexible.  |
| SSH_DEPLOY_KEY | Private ssh key for write access from main repo to build repo. |