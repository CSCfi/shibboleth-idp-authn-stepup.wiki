Stepup-proxy may serve as a OIDC provider or as SAML2 proxy to serve requests to perform MFA. Both of the scenarios use the same MFA authentication flow. MFA authentication flow uses so called stepup managers to perform the authentication.

Project offers two example files for MFA authentication flow and beans. These files should be adapted to suite your deployment scenario. The beans file contains also examples of stepup managers. 

* [mfa-flow.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/authn/mfa/mfa-flow.xml), example flow offered by the project.
* [mfa-beans.xml](https://github.com/CSCfi/stepup-proxy/blob/master/idp-ssointerceptor-impl-stepup/src/main/resources/flows/authn/mfa/mfa-beans.xml), example beans offered by the project.

# Stepup Manager (or Stepup Method)
Stepup manager manages Stepup accounts of certain type. The actual type of the account and behaviour depends on how stepup manager is initialized. Here are two examples from beans file. We make a short introduction on how to configure them.

```
<bean id="GoogleAuthStepUpManager"
		class="fi.csc.idp.stepup.impl.AttributeKeyBasedStorageStepUpAccountManager"
		scope="prototype" p:name="TOTP" p:attributeId="INTeppn"
		p:accountLimit="1" p:autoRemove="true" p:stepUpAccountStorage-ref="GAStepUpAccountStorage"
		p:accountID="GoogleAuthenticatorStepUpAccount">
</bean>

<bean id="SMSStepUpManager"
		class="fi.csc.idp.stepup.impl.AttributeTargetBasedStepUpAccountManager"
		scope="prototype" p:name="SMS Sender" p:AttributeId="INTmobile"
		p:AccountID="SMSStepUpAccount">
</bean>
```
What you can see from both of them that they require user attribute to initialize successfully. One needs `INTeppn` and the other `INTmobile`. If the attribute is missing the methods will not be listed as available one. Google manager requires also storage support, for storing the seeds. There are also parameters for maximum amount of stored accounts and flag to allow overwriting existing account if the maximum treshold is reached. SMS manager on the other hand requires no storage at all. Finally both of the beans are initialized with actual StepUpAccount beans `GoogleAuthenticatorStepUpAccount` and `SMSStepUpAccount`.

# Stepup Account
Stepup account is able to generate, send and verify the challenge. The project has implementations and example bean definitions for: 
* `LogStepUpAccount`: Write the challenge to shibboleth log, expects user to be able to read the log in to receive it. This is the most simple type of Stepup account available.
* `EmailStepUpAccount`: Send the challenge using email. Has to be initialized with user `email` address. 
* `SMSStepUpAccount`: Send the challenge using SMS (Twilio as provider). Has to be initialized with user `mobile` phone. 
* `SMSReceiverStepUpAccount`: Send the challenge to user using SMS (Twilio as provider) and expect user to reply with SMS. Has to be initialized with user `mobile` phone. 
* `GoogleAuthenticatorStepUpAccount`: Expects user to reply with TOTP code generated with seed registered to user. Has to be initialized with a key identifying the user account such as `eppn`.

Now if we look at example bean
```
<bean id="SMSStepUpAccount" class="fi.csc.idp.stepup.impl.ChallengeSenderStepUpAccount"
		scope="prototype" p:ChallengeGenerator-ref="ChallengeGenerator"
		p:ChallengeVerifier-ref="EqualVerifier" p:ChallengeSender-ref="SMSChallengeSender">
</bean>
```
We note that only the sending method `p:ChallengeSender-ref="SMSChallengeSender"` is specific to SMS. `p:ChallengeGenerator-ref="ChallengeGenerator"` and `p:ChallengeVerifier-ref="EqualVerifier"` are generic beans also served by other type of accounts. Both of those beans are also configurable to some extent. You may have impact on the form and length of generated challenge and also how reply is verified.
To some extent it is fairly easy to modify the existing behaviour or even create new type of stepup account.  