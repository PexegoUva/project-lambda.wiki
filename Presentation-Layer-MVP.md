In this layer I'm going to implement an **MVP** (movel-view-presenter) pattern to manage dependencies between **Views** and **Domain logic**. We will achieve clear boundaries between UI and Domain making use of **Presenters** (the brain of our project interface), that will make use of **UseCases** to provide needed information to views (and making them know nothing about that logic) as **Views** should be dumb (I only want to manage UI things there).

A good image explaining what MVP does:

![Model view presenter pattern](https://support.touchgfx.com/img/basic-concepts/software-architecture-mvp/mvp.png)

#### Structure example

The structure of the Presentation layer is all about boundaries between domain and presentation. As you can see in the image, we have the next main classes:

 - **Presenter** (in this case `loginPresenter`) that will connect views with domain logic.
 - **View** (in this case `loginView`) that will manage every UI related things, like showing errors, moving from Screens etc
 - **Model** (in this case `accessTokenModel`) that will take care of information presented in the view (by updating it, storing new info etc)

![presentation layer](https://i.imgur.com/Tpj3dW4.png)

#### Code example

**LoginPresenter**
![login presenter](https://i.imgur.com/cCYnF5V.png)

I'm making use of **Koin** to inject `postLogin` and `storeAccessToken` UseCases that will be used to get or send desired information to domain layer.

In the example provided, we have the `signInUser` method that gets click event from the `loginView` and send that information to domain by making use of the UseCase. At the end of the process, the method receives information wrapped in the **Either** object, and then we just need to check what is inside, and manage that case.

**LoginView**

![login view](https://i.imgur.com/iMOkuAo.png)

`loginView` is taking care of actions that happens in the `loginScreen`. For example show Toast message, or moving from `loginActivity` to `logoutActivity` etc

**LoginActivity** implements the View, and then manage everything related to the UI logic.

**AccessTokenModel**

![authentication model](https://i.imgur.com/NNWO42n.png)

This object keeps information related to the **AccessToken**. By the moment I only care about `sessionToken` but in the future we can add things like `expiration time` , `header things`, `token codifications` etc