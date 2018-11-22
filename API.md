User OTP secrets may be managed by a HTTP API. The API offers three methods, read, add and remove for maintaining user OTP secret.

## Read
Input Parameters:
* userid, user identifier.
* token, token that grants permissions to manage the user.
Successful Response Parameters:
* userid, user identifier.
* account, true if the user has a OTP secret, false otherwise

