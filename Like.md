The Like sub route is represented by ``/like``. It is used primary to like images.

## POST /like/:id
This sub route likes a image with a given id. It does receive a ``type ```params that can be 'like', dislike' or 'remove', that will dictate if the image will be liked, disliked or will remove the reaction. If received none of these it will act like a remove.

Middleware:
```
Authentication
```

Params: 
```
params: {
 :id : number, //image id
},
body: {
 type: string, // type of reaction
}
```

Response:
```
{
  message: 'success'
}

```

Errors:
```
- status 400 if image id or type param was missing
- status 500 if there was a problem creating the like
```
