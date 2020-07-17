#### Description
[Jacoco](https://www.jacoco.org/jacoco/) is a framework to manage `code-coverage` for Java and Kotlin languages. By using this with [Codecov](https://codecov.io/) we can show how the `code-coverage` is affected on each commit (codecov provides useful bots that add comments to Pull requests like [this one]())

To use Jacoco, you just have to config it like this:

```gradle
task jacocoTestReport(type: JacocoReport, dependsOn: ['testDebugUnitTest', 'connectedAndroidTest']) {
    reports {
        xml.enabled = true
        html.enabled = true
    }

    def fileFilter = ['**/R.class',
                      '**/R$*.class',
                      '**/*$ViewBinder*.*',
                      '**/*$InjectAdapter*.*',
                      '**/*Injector*.*',
                      '**/BuildConfig.*',
                      '**/Manifest*.*',
                      '**/*Test*.*',
                      '**/*Module*.*',
                      '**/*Failure*.*',
                      '**/*Application*.*',
                      '**/CiMattersApplication*.*',
                      'android/**/*.*'
    ]
    def debugTree = fileTree(dir: "$project.buildDir/tmp/kotlin-classes/debug", excludes: fileFilter)
    def mainSrc = "${project.projectDir}/src/main/java"

    sourceDirectories.setFrom files([mainSrc])
    classDirectories.setFrom files([debugTree])
    executionData.setFrom files(fileTree(dir: "$project.buildDir", includes: [
            "jacoco/testDebugUnitTest.exec",
            "outputs/code_coverage/debugAndroidTest/connected/**/*.ec"
    ]))
}
```

Then, you just need to execute `./gradlew jacocoTestReport` and this will generate `code-coverage` report that can be uploaded to Codecov or checked to know test health.