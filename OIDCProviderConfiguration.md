Stepup-proxy may serve as a OIDC provider to serve requests to perform MFA. Deployer should note that this module does not offer generic OIDC provider functionality. OIDC is used only as a means to request MFA from the proxy.

Project offers two example files for OIDC flow and beans. These files should be adapted to suite your deployment scenario.

* [mfarequest-flows.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/oidc/mfarequest/mfarequest-flows.xml), example flow offered by the project.
* [mfarequest-beans.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/oidc/mfarequest/mfarequest-beans.xml), example beans offered by the project.

## Bean configurations
### AttachOidcAuthenticationRequest
In this bean you will define the OIDC provider issuer information.

`<bean id="AttachOidcAuthenticationRequest" class="fi.csc.idp.stepup.impl.AttachOidcAuthenticationRequest"
		scope="prototype" p:issuer="MyIssuerValue">
</bean>`  



