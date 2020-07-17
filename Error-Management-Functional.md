#### Description
First of all, I am using [ArrowKT](https://arrow-kt.io/) as functional library to be able to achieve the **Functional Approach** on the error management. 

I am using this approach on the Error management because of two main points:
1. Error logic should not be managed during the process, but to tell user something unexpected is happening. This means that I want to take care of exceptions in the Presentation layer, and make this process kind of transparent in the rest of the layers.
2. Atomic logic. This means that I am sure that every code calls will be executed, no matter what (db errors, endpoint exceptions etc) as I will always wrap exceptions using [Try](https://arrow-kt.io/docs/0.10/apidocs/arrow-core-data/arrow.core/-try/) objects.

So, the process gets completed by adding [Either](https://arrow-kt.io/docs/0.10/apidocs/arrow-core-data/arrow.core/-either/) to the formula. **Repository** pattern will return this kind of object that contains errors in the Left part of the couple, and results in the Right part so we will be able to make use of [fold](https://arrow-kt.io/docs/0.10/optics/fold/) to check what is inside at the Presentation layer, and then manage errors or success depending on the situation.

#### Code example
![service try](https://i.imgur.com/3qI2RKG.png)

Here you can see that I'm making use of Try to wrap the fake `authenticationRepository` call, that may throw an exception if email or password are incorrect.

![either repository](https://i.imgur.com/7AdcVv8.png)

Then, in the Repository, I am generating Either response, to wrap exceptions to my own domain failures, and also the response.

![either-presenter](https://i.imgur.com/u9yaxyP.png)

At last, in the Presenter, I am making use of `fold` to check what is the result of the request.