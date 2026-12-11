# Change Log
All notable changes to this project will be documented in this file.

## 26Q4.0
### Breaking Changes:
- Image builds on `tapis/flaskbase:26.4.0` (Python 3.12, tapipy/tapisservice 26.4.0);
  was flaskbase 1.9.0 (Python 3.8).

### New features:
- `FLASKBASE_TAG` build arg: `make test FLASKBASE_TAG=latest` builds and tests against a
  locally built flaskbase (tapipy-tapisservice `make build-flask-local`).

### Bug fixes:
- From tapisservice 26.4.0: resilient tenant cache (boot retry, failed reloads keep the
  cached list) and self-healing service tokens.
- requirements.txt no longer pins `tapipy==1.8.4`, which downgraded the flaskbase tapipy;
  dropped the stray `make` and `poetry` entries.
- Test image uses pytest 8; pytest 5.1 does not run on Python 3.10+.


## 26Q3
### Breaking Changes:
- None.

### New features:
- None. Bumping version.

### Bug fixes:
- None.


## 26Q2
### Breaking Changes:
- None.

### New features:
- None. Bumping version.

### Bug fixes:
- None.


## 26Q1
### Breaking Changes:
- None.

### New features:
- None. Bumping version.

### Bug fixes:
- None.

## 25Q4
### Breaking Changes:
- None.

### New features:
- None. Bumping version.

### Bug fixes:
- None.

## 1.9.0 - 2025-07-07
### Breaking Changes:
- None.

### New features:
- validate_siteadmin_password added
- Updated to flaskbase:1.9.0

### Bug fixes:
- None.

## 1.8.4 - 2025-06-17
This releases fixes a validation problem on some requests.

### Breaking Changes:
- None.

### New features:
- Updated to flaskbase:1.8.4

### Bug fixes:
- None.

## 1.8.3 - 2025-04-08
This releases fixes a validation problem on some requests.

### Breaking Changes:
- None.

### New features:
- None.

### Bug fixes:
- Fixed some issues on requests without valid request data.
- Updated tapisservice to 1.8.3. Fixes issue where we validated against servers in openapi spec while spec only contains dev servers. This broke passing `Host $host` in proxy.

## 1.8.2 - 2025-02-12
This release provides utilities for OIDC auth with ./well-known/openid-configuration endpoint.

### Breaking Changes:
- None.

### New features:
- OIDCMetadataResource endpoint and tests. 

### Bug fixes:
- None.

## 1.4.0 - 2023-06-12
Updated tapisservice and changes that came with that. Incremental update.

### Breaking Changes:
- None

## 1.3.0 - 2023-03-12
This production point release adds support for Token Revocation in addition to bug
fixes.
NOTE: This version of Authenticator depends on the Site Router API for Token revocation, not
previously released. 

### Breaking Changes:
- None; Site Router is now required for revocation endpoints to function.

### New features:
- Add support for Token Revocation.
- Add support for configuring Tokens to serve all tenants at a site via the `tenants: ["*"]` configuration.

### Bug fixes:
- Fixes an issue with the update signing keys endpoint (PUT /v3/tokens/eys) (originally released in 1.2.4)
- Tokens API will no longer generate user tokens in the site-admin tenant. (originally released in 1.2.3)
- Fix issue where the JTI returned in JSON response did not match that of the generated refresh token 
in a response to POST requests generating refresh tokens. (originally released in 1.2.2).


## 1.2.4 - 2023-02-07
This release fixes an issue with the update signing keys endpoint (PUT /v3/tokens/eys)

### Breaking Changes:
- None.

### New features:
- None. 

### Bug fixes:
- Fixed an issue where PUT /tokens/keys results in exception even though key is updated (issue #6).

## 1.2.3 - 2022-09-15
This release prevents user tokens from being generated in the site-admin tenant. 

### Breaking Changes:
- None.

### New features:
- None. 

### Bug fixes:
- With this release, the Tokens API will no longer generate user tokens in the site-admin tenant. 
  See issue #5.


## 1.2.2 - 2022-09-02
This bug fix release fixes a small issue where Tokens API reported the JTI of the generated refresh
token incorrectly within the JSON body of its response to POST requests generating refresh tokens.

### Breaking Changes:
- None.

### New features:
- None. 

### Bug fixes:
- Fix issue where the JTI returned in JSON response did not match that of the generated refresh token 
in a response to POST requests generating refresh tokens.


## 1.2.1 - 2022-08-24
This preview release adds support for token revocation.

### Breaking Changes:
- None.

### New features:
- A new endpoint has been added for token revocation. See issue #4 for more details. 

### Bug fixes:
- None.



## 1.2.0 - 2022-06-03
No updates made as part of this release.

### Breaking Changes:
- None.

### New features:
- None.

### Bug fixes:
- None.


## 1.1.1 - 2022-04-16
This release fixes a bug in the Tokens API that prevented services from being able to generate service
tokens using a service JWT authentication mechanism (see issue #3). It also reverts Tokens API back to
using the `tapis/flaskbase` image, as the `tapis/flaskbase-plugins` image has now become the
official flaskbase image. 

### Breaking Changes:
- None.

### New features:
- None.


## 1.1.0 - 2022-03-01
This release converts the Tokens API to using the new `tapipy-tapisservice` plugin-based 
Tapis Python SDK and makes updates necessary for supporting deployment automation provided
by the Tapis Deployer project.

### Breaking Changes:
- None.

### New features:
- Convert Tokens API to using the new `tapis/flaskbase-plugins` image.
- Support the initial version of the Tapis Deployer deployment automation. 

### Bug fixes:
- None.

## 1.0.0 - 2021-07-31
Initial production release of the Tapis Tokens API with support for generating signed
JWTs for both users and services. The Tokens API also provides an administrative endpoint
for updating the public/private key pair used for signing tokens associated with a tenant.
This repository also includes the build files and source  code for the `tapis/keys-mgt` image,
a command-line utility for initializing the public/private keys associate with a new site or set
of tenants.

For more details, please see the documentations: https://tapis.readthedocs.io/en/latest/technical/authentication.html

Live-docs: https://tapis-project.github.io/live-docs/

### Breaking Changes:
- Initial release.

### New features:
 - Initial release.

### Bug fixes:
- None.


## 0.1.0 - 2020-2-1 (target)
### Added
- Initial alpha release.

### Changed
- No change.

### Removed
- No change.
