The Auth sub route is represented by ``/auth``. It is used primary for authenticationn operations.

## GET auth/google
This sub route is used to make the Oauth2 authentication. It is only a page to make Google's authentication. To start the authentication, you need to make your frontend be redirected to this page. **Some of theses routes are for google authentication and doesn't need to be used due to the fact that is used by own google authentication**

Params: 
```
None
```

Response:
```
Google Oauth2 web page
```

Errors:
```
None
```


## GET auth/google/redirect
This sub route is used by google authentication after authenticate in ``/auth/google``. this route will receive the user information of the previous authentication step and create two acess tokens: a jwt access token with 60s expiration and a refresh token to get another access token. These tokens will be put in the cookie with the respected keys 'jwt' and 'refreshToken'. 

Params:
```
Google User
```

Response:
```
Cookies: {
jwt: JWT token
refreshToken: JWT Token
}
Redirect to frontend
```

## POST /auth/token
This sub route is used to get another access token. It uses a refresh token as params as well a user id to get another new token with low expiration duration. 

Params:
```
Cookie: { 
   RefreshToken: String 
}
Body: {
   Userid: String
}
```

Response:
```
Cookies: {
  jwt: String JWT token
}
```

Errors: 
```
- 400 : if refresh token or user id was not sent
- 401 : refresh token does not exists at database
- 500 : if user passed with refresh token does not exists
```

## GET /auth/logout 
This sub route is used to logout. the frontend needs to be redirected to this route to be use. This route will logout from Google and clear all tokens used by api: ``jwt``, ``refreshToken``, ``G_AUTHUSE_H``. After that, it will redirect to the frontend again.

Middlewares:
```
Authenticated Route!
```

Params:
```
None
```

Response:
```
Redirect to frontend
```


