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
## Private API : Authentication method
I used a basic authentication mixed to a token method to authenticate a user to the private part of the API. The user calls **myUrl/api/v1/auth** and set a header request "Authorization" with the content : **Basic base64(username:password)** this will create a string like this -> Basic dGVzdDp0ZXN0 which contains the user's credentials. This is not the must secure way so you have to use it over HTTPS.

After that, the server send a unique token. For all private API calls, the user must pass this token in the http header **x-Auth-Token** in place of his credentials, so this time this is more secure. The token is valid only for 24 hours, so if the token will expired, a specific expiration error will display and the user have to authenticate again.

## Helpers
I created the `ApiBundle/Helpers/apiHelpers.php` file to help in specific situations, I use it essentially on the AuthController. It contains two methods : 

- displayError(...) : To display an error in xml or json, with a message and http code.
- getTokenError(...) : To check if a Token was pass in the http header and check if his valid. I use it to secure all api actions (in controllers) which need token authentification.

## Public / Private API paths
Follow [this link to](https://github.com/gollgot/blog-symfony#api) show API paths.