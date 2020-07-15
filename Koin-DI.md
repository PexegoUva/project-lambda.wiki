I'm using [Koin](https://insert-koin.io/) as the Dependency Injection framework. If you want to know more about DI pattern just check this post [DI](https://www.tutorialsteacher.com/ioc/dependency-injection#:~:text=Dependency%20Injection%20(DI)%20is%20a,class%20that%20depends%20on%20them.)

#### Code example

I think that I can explain how I'm using Koin by providing code examples:

![koin initialization](https://i.imgur.com/c1b6mwA.png)

In this image, you can see that I'm initializing Koin when the Application starts, so by doing this and providing all the modules of the APP, I will be able to initialize every object needed, so for example I will have available the `LoginPresenter` in the `LoginActivity` without the need of using the constructor in the code, just like that:

![koin inject](https://i.imgur.com/cf3HFtq.png)

At the end Koin gives us clean code as we reduce boilerplate as we do not need to initialize lot of Objects directly, as Koin makes that process automatically.