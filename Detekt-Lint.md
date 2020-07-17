#### Description
[Detekt](https://github.com/detekt/detekt) is a lint tool that wraps `ktlint` and gives you useful commands to ensure that everything is ok referring code linting like code smells, unused imports, extra spaces etc

The config used is like the next one:

```gradle
task detektLint(type: io.gitlab.arturbosch.detekt.Detekt) {
    description = "Running detekt and ktlint"
    failFast = true
    buildUponDefaultConfig = true
    source = files("app/src/main/java")
    include '**/*.kt'
    include '**/*.kts'
    exclude 'resources/'
    exclude 'build/'

    reports {
        xml.enabled = false
        html.enabled = false
        txt.enabled = false
    }
}
```

To run lint you just need to execute the next command `./gradlew detektLint`