#### Description
[Shot](https://github.com/Karumi/Shot) is a library to make `screenshot` testing (we can check if a screen is equals to the screenshot we made to ensure everything is ok in therms of UI). 

The steps to run these tests are quite simple:

 * First of all, we have to generate **Screenshots** to compare with by running the next command `./gradlew ./gradlew executeScreenshotTests -Precord`
 * Then, to run tests you will need to execute the next command `./gradlew executeScreenshotTests`

If there are some differences between Precorded screens and the test ones, Shot will throw errors during the testing.