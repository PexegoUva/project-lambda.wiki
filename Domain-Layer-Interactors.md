This layer will manage domain logic and also I'm going to implement **UseCases (Interactors)** that will connect with **Data layer** by making use of **Repository objects** to get desired information (providing boundaries between those two layers). At the end, this layer will receive a information from Data layer and then they will pass it to the Presenters to connect domain logic with the **Presentation layer**.

#### Structure example
The structure of the Domain layer is all about getting or creating desired data by making use of **RepositoryPattern**, and then telling Presenter that something has happen.

 - **UseCase** (in this case `postLogin` or `storeAccessToken`) that makes use of Repository to reach data layer.
 - **Domain object** (in this case `accessToken`) that takes care of information that comes or go to data layer.

![domain layer](https://i.imgur.com/Tpj3dW4.png)

#### Code example

**AccessToken**
![access token](https://i.imgur.com/tJ6TnFX.png)


**PostLoginUseCase**
![post login](https://i.imgur.com/ywL1fWW.png)
