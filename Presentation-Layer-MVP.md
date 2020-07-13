In this layer I'm going to implement an **MVP** (movel-view-presenter) pattern to manage dependencies between **Views** and **Domain logic**. We will achieve clear boundaries between UI and Domain making use of **Presenters** (the brain of our project interface), that will make use of **UseCases** to provide needed information to views (and making them know nothing about that logic) as **Views** should be dumb (I only want to manage UI things there).

A good image explaining what MVP does:

![Model view presenter pattern](https://support.touchgfx.com/img/basic-concepts/software-architecture-mvp/mvp.png)

#### Structure example

#### Code example