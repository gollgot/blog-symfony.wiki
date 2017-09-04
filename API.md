I created a custom REST API, I will describe all specifics things you need to now to understand and continue this project. All API source files are in the `src/ApiBundle` folder.

## Routes and Versionning
In the `ApiBundle/Resources/config/routing.yml` file, you'll find all the routes for the API. There are actually two routes, one for the first version of the API, one for the second. The boths point in their respective folder (e.g : ApiBundle/Controller/v1/MyController) and are prefixed by **api/v{number}**. (The v2 is actually not used, but I created it to try and prepare for later)

In the controllers, all action have their routes specified in comment annotations.

_Be carefull : Don't forget to add on your main app routing file, the declaration of the ApiBundle routing file ! Like that:_
```yml
# api routes are defined in the routing file of the ApiBundle
api:
    resource: "@ApiBundle/Resources/config/routing.yml"
```

## Returned formats
As a REST API, it can return datas in 2 formats : **JSON** and **XML**. The platform read the **Accept** HTTP Header, so if the user want JSON datas he have to set the **Accept -> application/json** and for XML : **Accept -> application/xml**. By default, the platform return JSON datas.

## Public API
Some ressources are public (don't need authentification), you just have to type one of the url below this text and you will have a response.

- **[GET]** myUrl/api/v1/posts.....................................-> All posts
- **[GET]** myUrl/api/v1/posts/{id}..............................-> One specific post
- **[GET]** myUrl/api/v1/categories............................-> All categories
- **[GET]** myUrl/api/v1/categories/{id}/posts........-> All posts contain in a specific categorie

## Private API
These ressouces are private. To access them, you must have an account on the website (no specific role), and get a token from the API to prove your entity when you send your request to see private ressources.

1. You have to authenticate to the API and get a token. To do that call the url : **myUrl/api/v1/auth** with a specific HEADER : Authorization => Basic base64(username:password) (e.g : Basic dGVzdDp0ZXN0). In production **you must use https over that**. If your credentials are good, the api will return your token (24 hours limited time). Each time your token will expired you have to do this process again (a specific error will return if the token expired).

2. Call one of the url below this text with your token in GET parameters.

- **[POST]** myUrl/api/v1/categories?token={token}.....................................-> Create a new categorie
  - Params : name = name | content = name of the categorie you want to create


## Private API : Authentication method
I used a basic authentication mixed to a token method to authenticate a user to the private part of the API. The user calls **myUrl/api/v1/auth** and set a header request "Authorization" with the content : **Basic base64(username:password)** this will create a string like this -> Basic dGVzdDp0ZXN0 which contains the user's credentials. This is not the must secure way so you have to use it over HTTPS.

After that, the server send a unique token. For all private API calls, the user must pass this token in the http header **x-Auth-Token** in place of his credentials, so this time this is more secure. The token is valid only for 24 hours, so if the token will expired, a specific expiration error will display and the user have to authenticate again.

## Swagger
TO DO