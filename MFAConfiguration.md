Stepup-proxy may serve as a OIDC provider or as SAML2 proxy to serve requests to perform MFA. Both of the scenarios use this same MFA authentication flow. 

Project offers two example files for MFA authentican flow and beans. These files should be adapted to suite your deployment scenario.

* [mfa-flow.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/authn/mfa/mfa-flow.xml), example flow offered by the project.
* [mfa-beans.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/authn/mfa/mfa-beans.xml), example beans offered by the project.

## Bean configurations