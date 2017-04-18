Stepup-proxy may serve as a SAML2 proxy that intercepts the authentication process to perform MFA. 

As the user is returning from the authenticating IdP Stepup-proxy intercepts the process and performs a check on the originally requested authentication context class. If that original authentication context class indicated that MFA is required proxy directs the user to MFA authentication flow. This process is controlled by following beans:

##   
