## Root Directory Proposed Layout
kapua
* lib
  * service-api
  * locator
  * commons
  * message
  * translator
  * transport
* services
  * account
  * auth
  * user
  * device-registry
  * device-management
  * data-store
  * tag
* apps
  * broker
  * console
  * api-gateway
* util
  * assembly
  * build-tools
  * dev-tools
* qa
  * qa
  * qa-openshift
* docs
* clients
  * client
  * kura-simulator
* CONTRIBUTING.md
* LICENSE
* README.md

## Service Directory Proposed Layout
kapua/services
* [service-name]
  * [service-name]-api
  * [service-name]-internal

### Example Services Directory Proposed Layout
kapua/services
* account-service
  * account-service-api
  * account-service-internal
* auth-service
  * authentication-api
  * authorization-api
  * auth-internal-shiro
