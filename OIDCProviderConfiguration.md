Stepup-proxy may serve as a OIDC provider to serve requests to perform MFA. Deployer should note that this module does not offer generic OIDC provider functionality. OIDC is used only as a means to request MFA from the proxy.

Project offers two example files for OIDC flow and beans. These files should be adapted to suite your deployment scenario.

* [mfarequest-flow.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/oidc/mfarequest/mfarequest-flow.xml), example flow offered by the project.
* [mfarequest-beans.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/oidc/mfarequest/mfarequest-beans.xml), example beans offered by the project.

## Bean configurations
### AttachOidcAuthenticationRequest
In this bean you will define the OIDC provider issuer information.

```
<bean id="AttachOidcAuthenticationRequest" class="fi.csc.idp.stepup.impl.AttachOidcAuthenticationRequest"
		scope="prototype" p:issuer="MyIssuerValue">
</bean>
```  

### VerifyClientRedirectUriOfOidcAuthenticationRequest
In this bean you may define all acceptable relying party client ids and redirect uris for them. If request contains either unlisted client id or redirect uri value user is directed to error page.

```
<bean id="VerifyClientRedirectUriOfOidcAuthenticationRequest"
		class="fi.csc.idp.stepup.impl.VerifyClientRedirectUriOfOidcAuthenticationRequest"
		scope="prototype">
		<property name="RedirectUris">
			<map>
				<entry>
					<key>
						<value>foo</value>
					</key>
					<list>
						<value>https://foo.bar/idp/Authn/SocialUserOpenIdConnectEnd
						</value>
					</list>
				</entry>
				<entry>
					<key>
						<value>foo2</value>
					</key>
					<list>
						<value>https://foo2.bar/idp/Authn/SocialUserOpenIdConnectEnd
						</value>
					</list>
				</entry>
			</map>
		</property>
</bean>
``` 
### ValidateRequestObjectOfOidcAuthenticationRequest
This bean configuration lists uris for client jwk keysets to verify the request object signed by client. Missing a key of failing the verification will result in error. The verification can be turned off by `p:noSignatureVerify` but that is not recommended. 

```
<bean id="ValidateRequestObjectOfOidcAuthenticationRequest"
		class="fi.csc.idp.stepup.impl.ValidateRequestObjectOfOidcAuthenticationRequest"
		scope="prototype" p:noSignatureVerify="false">
		<property name="JwkSetUris">
			<map>
				<entry key="foo" value="https://foo.bar/keyset/mfaclientkeyset.jwk" />
				<entry key="foo2" value="https://foo2.bar/keyset/mfaclientkeyset.jwk" />
			</map>
		</property>
	</bean>
```
### InitializeAttributeContext
This bean initializes the attribute context with information required to perform MFA authentication flow. MFA authentication flow relies on having specific attributes resolved beforehand. The configurations maps the incoming claims to shibboleth attributes. The example configuration assumes MFA authentication flow requires attributes `INTeppn` and `INTmobile` to perform and those values are received in request object in claims `eppn` and `mobile`.

```
<bean id="InitializeAttributeContext" class="fi.csc.idp.stepup.impl.InitializeAttributeContext"
		scope="prototype">
		<property name="claimToAttribute">
			<map>
				<entry key="eppn" value="INTeppn" />
				<entry key="mobile" value="INTmobile" />
			</map>
		</property>
</bean>
```
### RespondOidcMFARequest
This bean is configured with the private key used for signing the id token returned. The id token may be set to include also claims with values from the original request, in this example `eppn` and `mobile`. That has no other functionality but to satisfy the oidc requirement to send the values of the requested claims in response.
```
<bean id="RespondOidcMFARequest" class="fi.csc.idp.stepup.impl.RespondOidcMFARequest"
		scope="prototype" p:privKey-ref="JWTPrivateKey">
		<property name="tokenResponseClaims">
			<list>
				<value>eppn</value>
				<value>mobile</value>
			</list>
		</property>
</bean>

<bean id="JWTPrivateKey" class="net.shibboleth.ext.spring.factory.PrivateKeyFactoryBean"
		p:resource="../../../credentials/oidcjwkprivatekey.pem" />
```
