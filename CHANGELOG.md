# Changelog

## 0.9.0

_2026-03-07_

### ✨ Improvements
- Updated default ProGuard version to 7.8.2
- Removed deprecated call to `Configuration.isVisible`


## 0.8.0

_2025-02-13_

### ✨ Improvements
- Updated default ProGuard version to 7.6.1

### ℹ️ Miscellaneous
- Removed deprecated APIs
  - `val inJars: FileCollection`
  - `val outJars: FileCollection`
  - `val libraryJars: FileCollection`
  - `fun inJars(files: Any, filter: String = "")`
  - `fun outJars(file: Any, filter: String = "")`
  - `fun libraryJars(files: Any, filter: String = "")`


## 0.7.0

_2024-03-04_

### ✨ Improvements
- Updated default ProGuard version to 7.4.2
- Published artifacts are signed


## 0.6.0

_2023-07-01_

### ✨ Improvements
- Updated default ProGuard version to 7.3.2
- Move from the old `com.github` to the new `io.github` namespace


## 0.5.0

_2022-10-04_

### ✨ Improvements
- Improved string handling (for example allow splits in multibyte chars) when forwarding standard out/error of ProGuard to the Gradle logger


## 0.4.0

_2022-09-11_

### 🌟 Features
- Inputs and outputs are now accessible and modifiable
- A directory can now be used as output
- Easy configuration of JDK jmods via `jdkModules`
  This also has the benefit that the build cache entry can be reused between different operating systems because only the Java version is used as input instead of the platform specific jmods.

### Added APIs
- `val inputOutputGroups: MutableList<InputOutputGroup>`
- `inner class InputOutputGroup`
  - `val inputs: MutableList<InputEntry>`
  - `val outputs: MutableList<OutputEntry>`
  - `fun addInput(action: Action<InputEntry>)`
  - `fun addOutput(action: Action<OutputEntry>)`
- `inner class InputEntry`
  - `val classpath: ConfigurableFileCollection`
  - `val filter: Property<String>`
- `inner class OutputEntry`
   - `val archiveFile: RegularFileProperty`
   - `val directory`
   - `val filter: Property<String>`
- `val libraries: MutableList<LibraryEntry>`
- `inner class LibraryEntry`
  - `val classpath: ConfigurableFileCollection`
  - `val filter: Property<String>`
- `val inputClasspath: FileCollection`
- `val outputClasspath: FileCollection`
- `val libraryClasspath: FileCollection`
- `fun addInput(action: Action<InputEntry>)`
- `fun addOutput(action: Action<OutputEntry>)`
- `fun addInputOutputGroup(action: Action<InputOutputGroup>)`
- `fun addLibrary(action: Action<LibraryEntry>)`
- `val jdkModules: ListProperty<String>`

### Deprecated APIs
- `val inJars: FileCollection`
- `val outJars: FileCollection`
- `val libraryJars: FileCollection`
- `fun inJars(files: Any, filter: String = "")`
- `fun outJars(file: Any, filter: String = "")`
- `fun libraryJars(files: Any, filter: String = "")`


## 0.3.4

_2022-08-22_

## What's Changed
* Update proguard default version to 7.2.2 by @DC2-DanielKrueger in https://github.com/SgtSilvio/gradle-proguard/pull/4

## New Contributors
* @DC2-DanielKrueger made their first contribution in https://github.com/SgtSilvio/gradle-proguard/pull/4

**Full Changelog**: https://github.com/SgtSilvio/gradle-proguard/compare/v0.3.3...v0.3.4


## 0.3.3

_2022-03-09_

### ✨ Improvements
- Improved line ending handling when forwarding standard out/error of ProGuard to the Gradle logger


## 0.3.2

_2022-02-17_

### ✨ Improvements
- Proper standard out/error forwarding of ProGuard to the Gradle logger


## 0.3.1

_2021-11-01_

### 🐞 Bug fixes
- Fixed file path escaping for compatibility with Windows


## 0.3.0

_2021-10-17_

### 🌟 Features
- Use the java plugin's toolchain convention for every ProGuard task's java launcher


## 0.2.0

_2021-10-08_

### ✨ Improvements
- Improve/fix jar inputs (relate jars with filter, relate out jars with amount of in jars)


## 0.1.1

_2021-05-19_

### 🐞 Bug fixes
- Removed wrong Internal annotation (deprecated by Gradle)


## 0.1.0

_2021-05-18_
