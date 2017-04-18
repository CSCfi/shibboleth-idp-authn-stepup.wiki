Stepup-proxy may serve as a OIDC provider or as SAML2 proxy to serve requests to perform MFA. Both of the scenarios use this same MFA authentication flow. 

Project offers two example files for MFA authentican flow and beans. These files should be adapted to suite your deployment scenario.

* [mfa-flow.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/authn/mfa/mfa-flow.xml), example flow offered by the project.
* [mfa-beans.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/authn/mfa/mfa-beans.xml), example beans offered by the project.

## Bean configurations

### InitializeStepUpChallengeContext
This bean configures the available MFA method authentication context class list pairs. The actual methods used are defined by [StepUpManagers](StepUpManager). The MFA method used is defined by the first one successfully initialized StepUpManager that matches the requested authentication context class. 
```
<bean id="InitializeStepUpChallengeContext" class="fi.csc.idp.stepup.impl.InitializeStepUpChallengeContext"
		scope="prototype" p:httpServletRequest-ref="shibboleth.HttpServletRequest">
		<property name="stepUpMethods">
			<map>
				<entry key-ref="GoogleAuthStepUpManager" value-ref="AllStepUpContextes" />
				<entry key-ref="SMSReceiverStepUpManager" value-ref="FooStepUpContextes" />
				<entry key-ref="MailStepUpManager" value-ref="FooStepUpContextes" />
			</map>
		</property>
</bean>
```
See [mfa-beans.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/authn/mfa/mfa-beans.xml) for authentication context class definitions like `AllStepUpContextes`.

### InitializeRegistrationStepUpChallengeContext
This bean configures the available MFA method authentication context class list pairs for registration purposes. The example flow directs user to perform registration authentication if there are no existing active MFA accounts or if user wishes to manage the MFA accounts. It may be defined for example that user needs to verify SMS based OTP in order to selfregister TOTP device. The actual methods used are defined by [StepUpManagers](StepUpManager). The MFA method used is defined by the first one successfully initialized StepUpManager that matches the requested authentication context class. 
```
<bean id="InitializeRegistrationStepUpChallengeContext" class="fi.csc.idp.stepup.impl.InitializeStepUpChallengeContext"
		scope="prototype" p:httpServletRequest-ref="shibboleth.HttpServletRequest">
		<property name="stepUpMethods">
			<map>
				<entry key-ref="SMSStepUpManager" value-ref="AllStepUpContextes" />
			</map>
		</property>
</bean>
```

