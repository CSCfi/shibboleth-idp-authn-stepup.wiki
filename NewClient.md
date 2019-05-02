# Forming the trust relationship
Client needs to be added as a OIDC RP. See [MetadataConfiguration](https://github.com/CSCfi/shibboleth-idp-oidc-extension/wiki/MetadataConfiguration).

# Client Authentication Request
Client must use [Claims Parameter](https://openid.net/specs/openid-connect-core-1_0.html#ClaimsParameter) to pass the information required to perform OTP. The required set of claims and their names depends on configuration.

## Example 1 of claims parameter, TOTP + SMS bootstrap with default claim names.
When SMS bootstrapping is used the claims parameter must be placed to a signed [Request Object](https://openid.net/specs/openid-connect-core-1_0.html#JWTRequests)
    
    {
      "id_token":{
        "sub":{
           "value":"12345678"
       },
        "totp_key":{
           "value":"testdude@testdomain.com"
        },
        "mobile":{
           "value":"+358555818416"
        }
      }
    }

## Example 2 of claims parameter, TOTP and no SMS bootstrapping
   
    {
      "id_token":{
        "sub":{
           "value":"12345678"
       },
        "totp_key":{
           "value":"testdude@testdomain.com"
        }
      }
    }