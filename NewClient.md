# Forming the trust relationship
Client needs to be added as a OIDC RP. See [MetadataConfiguration](https://github.com/CSCfi/shibboleth-idp-oidc-extension/wiki/MetadataConfiguration).
# Client Authentication Request
Client must use [Claims Parameter](https://openid.net/specs/openid-connect-core-1_0.html#ClaimsParameter) to pass the information required to perform OTP. The required set of claims and their names depends on configuration.

## Example 1 of claims parameter, TOTP + SMS bootstrap with default claim names

    `{`
    `"id_token":{`
      `"sub":{`
         `"value":"12345678"`
      `},`
      `"otp_key":{`
         `"value":"testdude@testdomain.com"`
      `},`
      `"mobile":{`
         `"value":"+358555818416"`
      `}`
    `}`

