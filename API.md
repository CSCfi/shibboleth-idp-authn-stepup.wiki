User OTP secrets may be managed by a HTTP API. The API offers three methods, read, add and remove for maintaining user OTP secret.

## Read
Input Parameters:
* userid, user identifier.
* token, token that grants permissions to manage the user.

Successful Response Parameters (Code 200):
* userid, user identifier.
* account, true if the user has a OTP secret, false otherwise

Example:

    curl "https://example.com/idp/profile/api/read?userid=eppn@testdomain.com&token=token"
    {"userid":"eppn@testdomain.com","account":true}

Error Response is either 500 internal error or 403 carrying a response.
Error Response Parameters (Code 403):
* userid, user identifier.
* error, description of the error

Example: 

    curl "https://example.com/idp/profile/api/read?userid=eppn@testdomain.com&token=token"
    {"error":"token not validated to manage userid","userid":"eppn@testdomain.com"}
