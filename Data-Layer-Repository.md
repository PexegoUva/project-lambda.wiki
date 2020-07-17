This layer will implement a **Repository** pattern to make the process of getting data transparent to the programmer (I don't care if the data comes from an endpoint, db or cache) making use of Functional Approach using [Arrow](https://github.com/PexegoUva/project-lambda/wiki/Error-Management-Functional-Approach) to improve error management in it.

Image with and example of the Repository pattern:

![repository pattern](https://i.ibb.co/10ZxtCM/Repository-Pattern.png)

#### Structure example

The structure of the Data layer is all about implementing the Repository Pattern to make data query and commands transparent to the developer and the Domain layer.

 - **Repository** (in this case `authenticationRepository`) that will make data process transparent to the domain.
 - **DataStore** (in this case `authenticationDataStore`) that will provide factory to initialize network things, database things, cache things etc
 - **Service** (in this case `authenticationService`) that will wrap network calls (in this case fake but in the future real ones).
 - **DAO** (in this case `authenticationDao`) that will take care of Database calls, like inserting or deleting objects.
 - **API** (in this case `authenticationAPI`) that will take care of Endpoints calls. By the moment is a fake class, reaching nothing, but in the future can make use of [Retrofit](https://square.github.io/retrofit/) to make calls to other APIs.

![data layer](https://i.imgur.com/Tpj3dW4.png)

#### Code example