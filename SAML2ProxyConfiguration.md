Stepup-proxy may serve as a SAML2 proxy that intercepts the authentication process to perform MFA. 

Project offers two example files for SAML2 proxy flow and beans. These files should be adapted to suite your deployment scenario.

* [stepup-flow.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/intercept/stepup/stepup-flow.xml), example flow offered by the project.
* [stepup-beans.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/intercept/stepup/stepup-beans.xml), example beans offered by the project.

As the user is returning from the authenticating IdP Stepup-proxy intercepts the process and performs a check on the originally requested authentication context class. If that original authentication context class indicated that MFA is required proxy directs the user to MFA authentication flow. Thw whole process is controlled by following beans:


## CheckRequestedAuthenticationContext
This bean is used for determining if the originally requested authentication context class is such that MFA needs to be performed. MFA is performed only if originally requested authentication context class is listed as Stepup method in the bean.   
```
<bean id="CheckRequestedAuthenticationContext"
		class="fi.csc.idp.stepup.impl.CheckRequestedAuthenticationContext"
		scope="prototype" p:httpServletRequest-ref="shibboleth.HttpServletRequest">
		<property name="stepupMethods">
			<list>
				<ref bean="foobar" />
				<ref bean="foobar2" />
			</list>
		</property>
</bean>

<bean id="foobar" parent="shibboleth.SAML2AuthnContextClassRef"
		c:classRef="urn:test:foobar" />

<bean id="foobar2" parent="shibboleth.SAML2AuthnContextClassRef"
		c:classRef="urn:test:foobar2" />
```

## Note! Dependency to [ShipSP](https://github.com/Digipalvelutehdas/MPASSid-proxy/tree/master/idp-authn-impl-shibsp).
For the next two beans to be fully utilized also bean of [InitializeShibbolethSpAuthenticationContext](https://github.com/Digipalvelutehdas/MPASSid-proxy/blob/master/idp-authn-impl-shibsp/src/main/java/fi/okm/mpass/shibboleth/authn/impl/InitializeShibbolethSpAuthenticationContext.java) needs to be configured for authentication request mapping and also used in the relevant flow. `InitializeShibbolethSpAuthenticationContext` allows us to manipulate the value of authentication context class value requested from idp based on value received in original authentication request created by sp.

## CheckProvidedAuthenticationContext
This bean checks if the authentication context class provided by the idp is such that proxy does not need to perform MFA for the user. In the example configuration if sp has asked for a authentication context class requiring MFA and `idp.foo` has provided authentication context class `foobar3`, proxy does not perform MFA itself but trusts that `idp.foo` has done authentication as expected. This makes sense in a scenario some of the idps are capable of providing the same level authentication as the proxy (but maybe with different authentication context class value). 

```
<bean id="CheckProvidedAuthenticationContext"
		class="fi.csc.idp.stepup.impl.CheckProvidedAuthenticationContext"
		scope="prototype">
		<property name="trustedStepupProviders">
			<map>
				<entry>
					<key>
						<value>idp.foo</value>
					</key>
					<list>
						<ref bean="foobar3" />
					</list>
				</entry>
			</map>
		</property>
</bean>
```

## SetRequestedAuthenticationContext
If stepup authentication is chosen not to be performed the value of returned authentication context class is controlled by this bean. If there is a existing mapping for triplet idp,sp and returned authentication context class in `AuthenticationMethodMapping`, the value in response is set to defined one. As in example if `idp.foobar` returns `password` to `sp.foobar` the value in response will be `foobar3`. If no such triplet is found but there is matching entry for idp and sp in `PassThruuEntityLists` the value returned by idp is used in response. If no mappings exist the response value is left intact i.e. determined by the shibboleth idp implementation of the proxy.

The motivation for this bean is to provide possiblity to allow translation of authentication context classes between sp and idp and also to let authentication context class of originating idp to be passed to sp when suitable. The configuration method is not very scalable but more on the reserved side.
 

```
<bean id="SetRequestedAuthenticationContext"
		class="fi.csc.idp.stepup.impl.SetRequestedAuthenticationContext"
		scope="prototype" p:httpServletRequest-ref="shibboleth.HttpServletRequest">
		<property name="PassThruuEntityLists">
			<map>
				<entry>
					<key>
						<value>idp.foo</value>
					</key>
					<list>
						<value>sp.foo</value>
						<value>sp.bar</value>
					</list>
				</entry>
			</map>
		</property>
		<property name="AuthenticationMethodMapping">
			<map>
				<entry>
					<key>
						<value>idp.foobar</value>
					</key>
					<map>
						<entry>
							<key>
								<value>sp.foobar</value>
							</key>
							<map>
								<entry key-ref="password" value-ref="foobar3" />
							</map>
						</entry>
					</map>
				</entry>
			</map>
		</property>
	</bean>
```