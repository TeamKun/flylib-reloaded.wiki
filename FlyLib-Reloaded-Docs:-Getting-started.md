# Getting started
In order to use FlyLib Reloaded, you need to add the following to your dependencies.

[![](https://jitpack.io/v/TeamKun/FlyLib-Reloaded.svg)](https://jitpack.io/#TeamKun/FlyLib-Reloaded)  

<details>
<summary>Gradle Kotlin DSL</summary>
<div>

```gradle
repositories {
    maven("https://jitpack.io")
}
```
```gradle
dependencies {
    implementation("com.github.TeamKun:FlyLib-Reloaded:<VERSION>")
}

```
</div>
</details>

<details>
<summary>Gradle</summary>
<div>

```gradle
repositories {
    maven { url "https://jitpack.io" }
}
```
```gradle
dependencies {
    implementation "com.github.TeamKun:FlyLib-Reloaded:<VERSION>"
}

```
</div>
</details>

<details>
<summary>Maven</summary>
<div>

```maven
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
```maven
<dependency>
    <groupId>com.github.TeamKun</groupId>
    <artifactId>FlyLib-Reloaded</artifactId>
    <version>VERSION</version>
</dependency>

```
</div>
</details>

Add this in your JavaPlugin (in the entry point of your plugin).
```kotlin
class TestPlugin: JavaPlugin() {
    val flyLib = injectFlyLib()
}
```
This is all you need to do to activate it.  
  
**Next:**  
- **[Commands](https://github.com/TeamKun/FlyLib-Reloaded/wiki/FlyLib-Reloaded-Docs:-Commands)**  
- **[Menu](https://github.com/TeamKun/FlyLib-Reloaded/wiki/FlyLib-Reloaded-Docs:-Menu)**  
  
**Back: [Welcome](https://github.com/TeamKun/FlyLib-Reloaded/wiki/FlyLib-Reloaded-Docs:-Welcome)**