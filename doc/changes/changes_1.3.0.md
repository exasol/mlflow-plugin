# 1.3.0 - 2026-12-17

## Summary

This release adds support for accessing the MLflow REST API via an Exasol Virtual Schema and fixes a bug where array values returned by the REST API were not correctly converted to comma-separated strings.

Finally the release switches to [Trusted Publishing](https://docs.pypi.org/trusted-publishers/).

## Security Issues

This release fixes vulnerabilities by updating dependencies:

| Dependency | Vulnerability | Affected | Fixed in |
|------------|---------------|----------|----------|
| aiohttp | PYSEC-2026-3545 | 3.14.1 | 3.14.3 |
| aiohttp | PYSEC-2026-3546 | 3.14.1 | 3.14.2 |
| aiohttp | PYSEC-2026-3547 | 3.14.1 | 3.14.2 |
| aiohttp | PYSEC-2026-4365 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4366 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4367 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4368 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4369 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4370 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4371 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4389 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4391 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4392 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4393 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4394 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4395 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4397 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4398 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4399 | 3.14.1 | 3.14.4 |
| aiohttp | PYSEC-2026-4400 | 3.14.1 | 3.14.4 |
| anyio | PYSEC-2026-4024 | 4.13.0 | 4.14.2 |
| anyio | PYSEC-2026-4025 | 4.13.0 | 4.14.2 |
| black | CVE-2026-114134 | 26.5.1 | 26.10.1 |
| certifi | PYSEC-2026-4320 | 2026.5.20 | 2026.10.18 |
| cryptography | GHSA-537c-gmf6-5ccf | 46.0.7 | 48.0.1 |
| cryptography | PYSEC-2026-3552 | 46.0.7 | 50.0.0 |
| cryptography | PYSEC-2026-3553 | 46.0.7 | 49.0.0 |
| cryptography | PYSEC-2026-3554 | 46.0.7 | 49.0.0 |
| filelock | CVE-2026-112907 | 3.29.3 | 4.2.1 |
| filelock | CVE-2026-112909 | 3.29.3 | 4.2.1 |
| filelock | CVE-2026-112910 | 3.29.3 | 4.2.1 |
| filelock | CVE-2026-112913 | 3.29.3 | 4.2.1 |
| filelock | CVE-2026-112915 | 3.29.3 | 4.2.1 |
| filelock | CVE-2026-112935 | 3.29.3 | 4.2.1 |
| filelock | CVE-2026-112936 | 3.29.3 | 4.0.9 |
| filelock | CVE-2026-112939 | 3.29.3 | 4.2.1 |
| filelock | CVE-2026-112940 | 3.29.3 | 4.2.1 |
| filelock | CVE-2026-144333 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144334 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144335 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144336 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144338 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144339 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144340 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144342 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144352 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144353 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144381 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144382 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144383 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144384 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144385 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144386 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144387 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144388 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144389 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144391 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144392 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144393 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144394 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144395 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144403 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144404 | 3.29.3 | 4.3.0 |
| filelock | CVE-2026-144405 | 3.29.3 | 4.2.12 |
| gitpython | CVE-2026-110855 | 3.1.50 | 3.2.0 |
| gitpython | CVE-2026-110856 | 3.1.50 | 3.2.0 |
| gitpython | CVE-2026-110857 | 3.1.50 | 3.2.0 |
| gitpython | CVE-2026-110858 | 3.1.50 | 3.2.0 |
| gitpython | CVE-2026-110859 | 3.1.50 | 3.2.0 |
| gitpython | CVE-2026-114145 | 3.1.50 | 3.2.1 |
| gitpython | PYSEC-2026-3783 | 3.1.50 | 3.1.58 |
| gitpython | PYSEC-2026-3784 | 3.1.50 | 3.1.58 |
| gitpython | PYSEC-2026-3785 | 3.1.50 | 3.1.59 |
| gitpython | PYSEC-2026-3786 | 3.1.50 | 3.1.59 |
| gitpython | PYSEC-2026-3787 | 3.1.50 | 3.1.59 |
| gitpython | PYSEC-2026-3788 | 3.1.50 | 3.1.59 |
| gitpython | PYSEC-2026-3836 | 3.1.50 | 3.1.51 |
| gitpython | PYSEC-2026-3837 | 3.1.50 | 3.1.59 |
| gitpython | PYSEC-2026-3838 | 3.1.50 | 3.1.58 |
| gitpython | PYSEC-2026-3839 | 3.1.50 | 3.1.51 |
| gitpython | PYSEC-2026-3840 | 3.1.50 | 3.1.58 |
| gitpython | PYSEC-2026-3841 | 3.1.50 | 3.1.58 |
| gitpython | PYSEC-2026-3843 | 3.1.50 | 3.1.58 |
| gitpython | PYSEC-2026-3947 | 3.1.50 | 3.1.51 |
| gitpython | PYSEC-2026-3948 | 3.1.50 | 3.1.57 |
| gitpython | PYSEC-2026-3949 | 3.1.50 | 3.1.57 |
| gitpython | PYSEC-2026-3950 | 3.1.50 | 3.1.56 |
| gitpython | PYSEC-2026-3951 | 3.1.50 | 3.1.55 |
| gitpython | PYSEC-2026-3952 | 3.1.50 | 3.1.54 |
| gitpython | PYSEC-2026-3953 | 3.1.50 | 3.1.54 |
| gitpython | PYSEC-2026-3981 | 3.1.50 | 3.1.53 |
| gitpython | PYSEC-2026-3982 | 3.1.50 | 3.1.60 |
| gitpython | PYSEC-2026-3984 | 3.1.50 | 3.1.60 |
| gitpython | PYSEC-2026-3995 | 3.1.50 | 3.1.54 |
| graphql-core | CVE-2026-75507 | 3.2.11 | 3.2.12 |
| graphql-core | CVE-2026-75508 | 3.2.11 | 3.2.12 |
| mlflow | CVE-2026-116691 | 3.11.1 | 3.17.0 |
| mlflow | CVE-2026-53995 | 3.11.1 | 3.18.0 |
| mlflow | GHSA-gqvg-gmmx-x4hm | 3.11.1 | 3.15.0 |
| mlflow | PYSEC-2026-3686 | 3.11.1 | 3.13.0rc0 |
| mlflow | PYSEC-2026-3687 | 3.11.1 | 3.15.0 |
| msgpack | CVE-2026-114613 | 1.2.0 | 1.2.3 |
| msgpack | PYSEC-2026-3625 | 1.2.0 | 1.2.1 |
| multidict | PYSEC-2026-4244 | 6.7.1 | 6.9.1 |
| opentelemetry-api | CVE-2026-114603 | 1.42.1 | 1.45.1 |
| opentelemetry-api | CVE-2026-126360 | 1.42.1 | 1.45.2 |
| pillow | CVE-2026-112390 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112391 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112393 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112395 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112399 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112400 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112401 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112404 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112406 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112891 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112892 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112893 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112894 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112895 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112897 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112899 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-112900 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-128066 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-128067 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-96638 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-96640 | 12.2.0 | 13.0.0 |
| pillow | CVE-2026-96778 | 12.2.0 | 13.0.0 |
| pillow | GHSA-78g4-xqwv-q3g8 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-2253 | 12.2.0 | 12.3.0 |
| pillow | PYSEC-2026-2254 | 12.2.0 | 12.3.0 |
| pillow | PYSEC-2026-2255 | 12.2.0 | 12.3.0 |
| pillow | PYSEC-2026-2256 | 12.2.0 | 12.3.0 |
| pillow | PYSEC-2026-2257 | 12.2.0 | 12.3.0 |
| pillow | PYSEC-2026-3451 | 12.2.0 | 12.3.0 |
| pillow | PYSEC-2026-3452 | 12.2.0 | 12.3.0 |
| pillow | PYSEC-2026-3453 | 12.2.0 | 12.3.0 |
| pillow | PYSEC-2026-3454 | 12.2.0 | 12.3.0 |
| pillow | PYSEC-2026-3493 | 12.2.0 | 12.3.0 |
| pillow | PYSEC-2026-3494 | 12.2.0 | 12.3.0 |
| pillow | PYSEC-2026-3495 | 12.2.0 | 12.3.0 |
| pillow | PYSEC-2026-3496 | 12.2.0 | 12.3.0 |
| pillow | PYSEC-2026-4326 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4327 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4328 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4329 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4330 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4331 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4332 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4333 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4334 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4335 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4336 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4337 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4338 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4339 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4340 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4341 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4342 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4343 | 12.2.0 | 13.0.0 |
| pillow | PYSEC-2026-4363 | 12.2.0 | 13.0.0 |
| pip | PYSEC-2026-3721 | 26.1.2 | 26.2 |
| pip | PYSEC-2026-3721 | 26.1.2 | 26.2.0 |
| pyasn1 | CVE-2026-119194 | 0.6.3 | 0.6.5 |
| pyasn1 | CVE-2026-119195 | 0.6.3 | 0.6.5 |
| pyasn1 | CVE-2026-119196 | 0.6.3 | 0.6.5 |
| pyasn1 | CVE-2026-119197 | 0.6.3 | 0.6.5 |
| pyasn1 | PYSEC-2026-3455 | 0.6.3 | 0.6.4 |
| pyasn1 | PYSEC-2026-3456 | 0.6.3 | 0.6.4 |
| pyasn1 | PYSEC-2026-3457 | 0.6.3 | 0.6.4 |
| pylint | CVE-2026-114608 | 4.0.5 | 4.0.9 |
| soupsieve | CVE-2026-126190 | 2.8.4 | 4.0.0 |
| soupsieve | CVE-2026-126191 | 2.8.4 | 3.0.2 |
| soupsieve | CVE-2026-126192 | 2.8.4 | 2.10.0 |
| soupsieve | CVE-2026-126193 | 2.8.4 | 3.0.2 |
| soupsieve | PYSEC-2026-4170 | 2.8.4 | 2.9.0 |
| soupsieve | PYSEC-2026-4171 | 2.8.4 | 2.9.0 |
| sqlparse | PYSEC-2026-3696 | 0.5.5 | 0.6.0 |
| sqlparse | PYSEC-2026-3697 | 0.5.5 | 0.6.0 |
| sqlparse | PYSEC-2026-3698 | 0.5.5 | 0.6.0 |
| sqlparse | PYSEC-2026-3699 | 0.5.5 | 0.6.0 |
| sqlparse | PYSEC-2026-3923 | 0.5.5 | 0.6.0 |
| starlette | PYSEC-2026-249 | 1.3.0 | 1.3.1 |
| tornado | CVE-2026-115927 | 6.5.7 | 6.6 |
| tornado | CVE-2026-116577 | 6.5.7 | 6.6 |
| tornado | CVE-2026-116578 | 6.5.7 | 6.6 |
| tornado | CVE-2026-126347 | 6.5.7 | 6.6.1 |
| tornado | GHSA-3hv7-mjh2-fv65 | 6.5.7 | 6.5.9 |
| tornado | GHSA-8423-8fgw-73vq | 6.5.7 | 6.5.8 |
| tornado | GHSA-c2m8-h5v5-343r | 6.5.7 | 6.5.9 |
| tornado | GHSA-chx6-46f5-w4vp | 6.5.7 | 6.5.9 |
| tornado | GHSA-wwv5-g3v4-889x | 6.5.7 | 6.5.8 |
| tornado | PYSEC-2026-3928 | 6.5.7 | 6.5.8 |
| urllib3 | PYSEC-2026-4175 | 2.7.0 | 2.8.0 |
| urllib3 | PYSEC-2026-4176 | 2.7.0 | 2.8.0 |
| urllib3 | PYSEC-2026-4177 | 2.7.0 | 2.8.0 |
| virtualenv | CVE-2026-113714 | 21.4.2 | 21.14.9 |
| virtualenv | CVE-2026-113717 | 21.4.2 | 21.14.9 |
| virtualenv | PYSEC-2026-4011 | 21.4.2 | 21.7.12 |
| virtualenv | PYSEC-2026-4012 | 21.4.2 | 21.7.11 |
| virtualenv | PYSEC-2026-4013 | 21.4.2 | 21.7.13 |
| virtualenv | PYSEC-2026-4014 | 21.4.2 | 21.7.12 |
| virtualenv | PYSEC-2026-4372 | 21.4.2 | 21.14.10 |
| virtualenv | PYSEC-2026-4374 | 21.4.2 | 21.14.9 |
| virtualenv | PYSEC-2026-4375 | 21.4.2 | 21.14.9 |
| virtualenv | PYSEC-2026-4377 | 21.4.2 | 21.14.9 |
| virtualenv | PYSEC-2026-4378 | 21.4.2 | 21.14.9 |
| virtualenv | PYSEC-2026-4379 | 21.4.2 | 21.14.9 |
| virtualenv | PYSEC-2026-4380 | 21.4.2 | 21.14.9 |
| virtualenv | PYSEC-2026-4381 | 21.4.2 | 21.14.9 |
| virtualenv | PYSEC-2026-4382 | 21.4.2 | 21.14.9 |
| virtualenv | PYSEC-2026-4384 | 21.4.2 | 21.14.7 |
| virtualenv | PYSEC-2026-4385 | 21.4.2 | 21.14.4 |
| virtualenv | PYSEC-2026-4386 | 21.4.2 | 21.14.2 |
| virtualenv | PYSEC-2026-4387 | 21.4.2 | 21.14.2 |
| werkzeug | PYSEC-2026-4312 | 3.1.8 | 3.1.9 |

## Features

* #84: Render `Column` as Json as required for Virtual Schema API
* #90: Configured names of Virtual Schema tables
* #91: Added basic functions for Virtual Schema management
* #96: Added `AdapterProperties`
* #99: Added RequestHandler
* #103: Added Virtual Schema custom implementation for MLflow REST API
* #95: Supported attribute `comma_sep` for array values returned by REST API
* #101: Replaced `AdapterProperties` by `PropertyValidator`
* #114: Added class `TableRewriterWithSubQuery`
* #97: Handled mandatory parameters for specific UDFs

## Bugfixes

* #140: Fixed failure when retrieving MLflow Model Versions with multiple aliases
* #128: Fixed generated UDF documentation

## Documentation

* #88: Added information about which UDF input parameters are mandatory
* #117: Described Virtual Schema deployment in the user guide

## Refactorings

* #77: Updated workflows to `exasol-toolbox` 8.2.0
* #81: Update workflows to `exasol-toolbox` 10.0.0
* #82: Moved constant `ALL_ENDPOINTS` to package `rest_api`
* #86: Added pytest CLI option `--db-schema`
* #106: Changed interface of `RequestHandler`
* #109: Added integration tests for Virtual Schema implementation
* #110: Added class `QueryRewriter`
* #112: Added class `TableRewriter`
* #126: Moved deployment scripts into one single place, i.e. directory `exasol/mlflow_plugin/deploy`
* #121: Added integration test for deployment script
* #122: Added CI check to verify generated parts of the documentation are up-to-date
* #133: Updated to `exasol-toolbox` 10.4.0
* #152: Removed support for Python 3.10, re-added support for Python 3.14, and updated to exasol-toolbox version 12.0.0
* #158: Switched to Trusted Publishing

## Dependency Updates

### `main`

* Updated dependency `exasol-bucketfs:2.2.0` to `2.4.1`
* Updated dependency `mlflow:3.11.1` to `3.18.2`
* Removed dependency `mlflow-skinny:3.11.1`

### `dev`

* Updated dependency `exasol-python-extension-common:0.15.0` to `1.2.1`
* Updated dependency `exasol-toolbox:8.2.0` to `14.0.1`
* Updated dependency `pytest-exasol-backend:1.4.1` to `1.5.1`
* Updated dependency `pytest-exasol-slc:1.0.1` to `1.2.1`
