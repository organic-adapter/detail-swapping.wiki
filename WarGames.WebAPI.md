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

A POST request towards /api/logon/login with a body of:
```JSON
{
  "userName":"whatever userName you have in your user secrets",
  "password":"whatever password matches"
}
```
is enough to get a bearer token.

That bearer token is enough to call all of the end points we have annotated with [Authorize]. As long as your Authorization headers are set with that token it'll let you through. Without it you'll get a 401 response status.