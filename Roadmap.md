# Roadmap

In the following you find a list of milestones with the expected features.
Notice that the frontend and its backend are currently handled as one topic but have separately deployable artifacts.

## ~~Milestone 1~~ ✅
### ~~Groundwork~~
* ~~Create frontend project~~
  * ~~Configure Webpack, TSLint and Prettier~~
  * ~~Mock authentication in development mode~~
  * ~~Add simple logger~~
  * ~~Navigation exists~~
* ~~Create backend project~~

## ~~Milestone 2~~ ✅
### ~~Mocked UI~~

* ~~Unauthenticated user can log in~~
* ~~Protected Routes forward to login page and are hidden for unauthenticated users~~
* ~~Authenticated user can run tests~~

## Milestone 3
### Local development environment

* Deployable artifacts
* Setup local Kubernetes cluster
* Deployment of the services into the local cluster (ui can speak with the backend)

## Milestone 4
### Mocked UI

* Unauthenticated user can create new accounts

### Backend integration

* Unauthenticated user can create new accounts
* Unauthenticated user can log in
* Authenticated user is still logged in when refreshing the page
* Authenticated user can run tests