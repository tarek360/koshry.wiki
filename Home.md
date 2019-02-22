## How to write Koshry Rules?

Two options:
### 1. Write a custom rule
  - [Your first custom Koshry rule](https://medium.com/@Tarek360/your-first-koshry-rule-c6648ac34ca2).
### 2. Use the ready rules from Koshry

Koshry has ready rules to apply on the git diff of your pull request:

#### Line Rule
- Use it when you want to apply a condition to all of the added and modified lines in the pull request.
- if the condition is met, Koshry will add a new issue to the report.
- The added issue contains the file path, line number, level of issue and the report title.

```kotlin
val rule = lineRule {
    reportTitle = "Don't use android.util.Log, use our custom Logger"
    issueLevel = WARN()
    condition = { file , line -> line.text.contains("android.util.Log") }
}
```

- The generated issue will be like this screenshot:
<img align="center" width="600" alt="Koshry Line Rule" src="https://user-images.githubusercontent.com/8615768/52756889-6953a480-3035-11e9-9d77-49298ecc82ef.png">

#### 2. File Rule
- Use it when you want to apply a condition to all of the added and modified files in the pull request.
- if the condition is met, Koshry will add a new issue to the report.
- The added issue contains the file path, level of issue and the report title.

```kotlin
val rule = fileRule {
    reportTitle = "Don't add new Java files, use Kotlin instead."
    issueLevel = ERROR()
    condition = { file ->
        file.isAdded && file.name.endsWith(".java")
    }
}
```

#### 3. Protected File Rule
- Protect a list of files to be changed by any pull request author.
- Exclude some an author or more from this rule if you want.

```kotlin
val rule = protectedFileRule {
    reportTitle = "Files are protected and can't be modified, ask @tarek360 to modify"
    issueLevel = ERROR()
    files {
        filePath = "dependencies.kts"
        filePath = ".circleci/config.yml"
    }
    excludeAuthors {
        author = "tarek360"
    }
}
```

