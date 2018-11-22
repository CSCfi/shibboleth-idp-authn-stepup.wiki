User OTP secrets may be managed by a HTTP API. The API offers three methods, read, add and remove for maintaining user OTP secret.

## Read
This method may used to query the existence of the user OTP secret.

Input Parameters:
* userid, user identifier.
* token, token that grants permissions to manage the user.

Successful Response Parameters (Code 200):
* userid, user identifier.
* account, true if the user has active OTP secret, false otherwise

Example:

    curl "https://example.com/idp/profile/api/read?userid=eppn@testdomain.com&token=token"
    {"userid":"eppn@testdomain.com","account":true}

Error Response is either 500 internal error or 403 carrying a response.

Error Response Parameters (Code 403):
* userid, user identifier.
* error, description of the error

Example: 

    curl "https://example.com/idp/profile/api/read?userid=eppn@testdomain.com&token=wrongtoken"
    {"error":"token not validated to manage userid","userid":"eppn@testdomain.com"}

## Remove
This method may used to remove the user OTP secret. Removing nonexisting secret is not considered an error.

Input Parameters:
* userid, user identifier.
* token, token that grants permissions to manage the user.

Successful Response Parameters (Code 200):
* userid, user identifier.

Example:

    curl "https://example.com/idp/profile/api/remove?userid=eppn@testdomain.com&token=token"
    {"userid":"eppn@testdomain.com"}

Error Response is either 500 internal error or 403 carrying a response.

Error Response Parameters (Code 403):
* userid, user identifier.
* error, description of the error

Example: 

    curl "https://example.com/idp/profile/api/remove?userid=eppn@testdomain.com&token=wrongtoken"
    {"error":"token not validated to manage userid","userid":"eppn@testdomain.com"}

## Add
This method may used to add OTP secret for the user. By default, old secret cannot be overwritten.
Input Parameters:
* userid, user identifier.
* token, token that grants permissions to manage the user.
* value, value of the OTP secret. Optional, if not set one is created.
* forceUpdate, if set to true, new OTP secret is created even if old one exists.

Successful Response Parameters (Code 200):
* userid, user identifier.
* value, value of the OTP secret. 

Example:

    curl "https://example.com/idp/profile/api/add?userid=eppn@testdomain.com&token=token"
    {"userid":"eppn@testdomain.com", "value":"4Y6UTBXBQWJCI75K"}

Error Response is either 500 internal error or 403 carrying a response.

Error Response Parameters (Code 403):
* userid, user identifier.
* error, description of the error

Example: 

    curl "https://example.com/idp/profile/api/remove?userid=eppn@testdomain.com&token=token"
    {"error":"Cannot add more accounts to user","userid":"eppn@testdomain.com"}
