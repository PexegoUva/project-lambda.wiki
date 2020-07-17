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

As you can see I'm making use of **Koin** to inject `postLogin` and `storeAccessToken` UseCases, and then it takes care of calling `loginView` and UseCases whenever is needed

**LoginView**

![login view](https://i.imgur.com/iMOkuAo.png)

As you can see, `loginView` is taking care of actions that happens in the `loginScreen`. For example show Toast message, or moving from `loginActivity` to `logoutActivity` etc

**AccessTokenModel**

![authentication model](https://i.imgur.com/NNWO42n.png)

As you can see, it keep information related to the **AccessToken**. By the moment I only care about `sessionToken` but in the future we can add things like `expiration time` , `header things`, `token codifications` etc