The Image sub route is represented by ``/images``. It is used primary for image operations.

## GET /images
This sub route is used to get the most recent images. It checks if user is authenticated or not to return if the image was liked or not. It only takes as page as params to make the pagination. Every page has 20 images.

Middleware:
```
Anonymous Authentication
```

Params: 
```
query: {
 page: number, page that will be queried
}
```

Response:
```
{
  images: Array<{
    id: number,
    title: string, // image title 
    url: string, // image url to download the image
    likesCount: number, // image likes count
    dislikesCount: number, // image dislikes count
    liked?: boolean, // if current user liked the image
    disliked?: boolean, // if current user disliked
  }>
}

```

Errors:
```
None
```

## POST /images
This sub route is used to upload a image.

Middleware: 
```
Authenticated
```

Params:
```
Form-data{
  title: string, //Image title
  image: File, //Image file
}
```
response
```
{
id: number, //Created image id
title: string, //Created image title
url: string, //Created image url
}
```


Error: 
```
{
  - status 422: {title: Image Upload Error} // there was a problem to upload file to s3 bucket
  - status 500: {title: Internal server Error} // there was a problem when creating a image in database
}
```

## DELETE /image/:id 
This sub route is used delete image with a given id. Only user owner can delete the image.

Params:
```
  :id :  number // requested image id to be deleted
```

Response:
```
{
  msg: string //delete sucessful deleted
}
```

Error:
```
 404 - Image does not exist 
 401 - User is not owner of the image
```


## GET /image/:id
This sub route is used to get a image with a given id. This route is not used by frontend and currently doesn't get likes.

Params:
```
  :id :  number // requested image id
```

Response:
```
{
    id: number,
    title: string, // image title 
    url: string, // image url to download the image
}
```

Error:
```
None
```


