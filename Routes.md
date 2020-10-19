This section will show information about the api routes:

- [Auth Subroute](https://github.com/mandoju/ImageVerse-backend-api/wiki/Auth)
- [Image Subroute](https://github.com/mandoju/ImageVerse-backend-api/wiki/Image)
- [Like Subroute](https://github.com/mandoju/ImageVerse-backend-api/wiki/Like)

## Middlewares

### Authenticated
This middleware will check if the request is authenticated by jwt token , checking if it exist and has not expired. If everything is ok, will pass.
errors
```
- 401: Unauthorized , if jwt token is not set or expired
```