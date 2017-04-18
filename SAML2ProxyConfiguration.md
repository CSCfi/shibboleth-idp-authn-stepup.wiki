Stepup-proxy may serve as a SAML2 proxy that intercepts the authentication process to perform MFA. 

Project offers two example files for SAML2 proxy flow and beans. These files should be adapted to suite your deployment scenario.

* [stepup-flow.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/intercept/stepup/stepup-flow.xml), example flow offered by the project.
* [stepup-beans.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/intercept/stepup/stepup-beans.xml), example beans offered by the project.

As the user is returning from the authenticating IdP Stepup-proxy intercepts the process and performs a check on the originally requested authentication context class. If that original authentication context class indicated that MFA is required proxy directs the user to MFA authentication flow. Thw whole process is controlled by following beans:

## CheckRequestedAuthenticationContext   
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

<bean id="foobar" parent="shibboleth.SAML2AuthnContextClassRef"
		c:classRef="urn:test:foobar2" />
```