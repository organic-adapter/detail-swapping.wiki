It's not a good representation of a secure system if there isn't any authentication. Normally we would use an identity provider. However, we are going to mock the behavior (in a way still more secure than many systems I've witnessed).

The Web API intends you to use Visual Studio user secrets to store the MockSecurity needed by all of the configurations for the JWT Authorization.

```JSON
  "MockSecurity": {
    "Users": {
      "JOSHUA": "",
      "Example":  "User"
    },
    "Jwt": {
      "Audience": "The woooooorld",
      "Issuer": "Some secret spy organization",
      "Key": "*****************************************"
    }
  }
```