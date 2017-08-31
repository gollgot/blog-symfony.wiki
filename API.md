# API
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

## Swagger
TO DO