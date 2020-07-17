This layer will manage domain logic and also I'm going to implement **UseCases (Interactors)** that will connect with **Data layer** by making use of **Repository objects** to get desired information (providing boundaries between those two layers). At the end, this layer will receive a information from Data layer and then they will pass it to the Presenters to connect domain logic with the **Presentation layer**.

#### Structure example
The structure of the Domain layer is all about getting or creating desired data by making use of **RepositoryPattern**, and then telling Presenter that something has happen.

 - **UseCase** (in this case `postLogin` or `storeAccessToken`) that makes use of Repository to reach data layer.
 - **Domain object** (in this case `accessToken`) that takes care of information that comes or go to data layer.

![domain layer](https://i.imgur.com/Tpj3dW4.png)

#### Code example

**AccessToken**
![access token](https://i.imgur.com/tJ6TnFX.png)

AccessToken is taking care of parsing domain information into data layer entities, to be able to create objects for example, and also will receive information from data layer (like the one retrieved from a success login call).

**PostLoginUseCase**
![post login](https://i.imgur.com/ywL1fWW.png)

As you can see, PostLogin is making use of **AuthenticationRepository** (previously injected by Koin) to execute, in this case, a login from the current user.

PD: As by the moment we are making use of non-blocking calls (fake endpoints and SharedPreferences) we don't need to implement anything related to execution on other threads than **MainUI**. But as an improvement, we could implement Kotlin [Coroutines](https://kotlinlang.org/docs/reference/coroutines-overview.html) and make use of abstract UseCase to add that logic to the `execute` method.