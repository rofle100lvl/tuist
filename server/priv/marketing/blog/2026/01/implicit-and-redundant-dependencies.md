---
title: "Implicit and Redundant Dependencies in Xcode: How to Find and Remove Them"
description: How implicit and redundant dependencies break builds in Xcode projects, how to detect them, and how cleaning them up improves CI stability and build performance.
author: Roman Gorbenko
date: 2026-01-XX
category: Engineering
---

Developing modular iOS applications comes with its own set of challenges. One that I encountered while working on the Yandex Travel app was inconsistent builds: CI would fail on nearly every pull request with the infamous **“No such module”** error.

That was my first real encounter with **implicit dependencies** in our project.

In this post, I’ll explain:

- why this error occurs and what implicit dependencies are
- how they affect project stability
- how to find and eliminate them
- and finally, how to identify and remove redundant dependencies to speed up builds

## What are implicit dependencies

**Implicit dependencies** are modules that are imported in code but are not declared as dependencies in the project manifest (for example, Target Dependencies in Xcode).

### Example

Suppose we have two targets: **A** and **B**.

In `A.swift`, we import `TargetB`.

However, in Xcode settings for target **A**, the *Target Dependencies* section is empty.

If we try to build target **A** directly, the build fails.

However, if target **B** is built first and only then target **A**, the build unexpectedly succeeds.

This behavior is inconsistent: the result depends on whether target **B** was already built before target **A** started building.

## How Xcode build works

To understand why implicit dependencies occur, let’s look at how Xcode builds projects.

1. Xcode constructs a dependency graph between targets.
2. Targets are built from leaves to the root (the root is usually the host app target).
3. All built modules are stored in **DerivedData**.

DerivedData contains two important directories: **Build** and **Index.noindex**.  
Compiled targets are placed under:

Build/Products/Debug-iphonesimulator

4. When building a target, Xcode invokes `swiftc` and passes paths to all previously built artifacts:

/Applications/Xcode.app/.../swiftc -module-name A  
-I /Users/.../DerivedData/Build/Products/Debug-iphonesimulator  
-F /Users/.../DerivedData/Build/Products/Debug-iphonesimulator  

The `-I` flag adds all already built targets to the compiler’s import search paths. Because of this, Xcode does **not** validate whether a dependency was declared in the manifest. If a module exists in DerivedData, it can be imported.

This is why a target may successfully import a module that was never explicitly added to *Target Dependencies*.

## Why this is a problem

The main danger of implicit dependencies is the mismatch between local builds and CI builds.

Locally, the project may build “by chance” if required modules already exist in DerivedData. On CI, where everything is built from scratch, the build fails immediately.

As a result, developers spend time debugging and re-running pipelines.

If module relationships rarely change, CI might stay stable. But if you actively refactor and modify dependencies, these errors can appear frequently.

## How to find implicit dependencies

To eliminate implicit dependencies, we must first identify them.

For us, an implicit dependency is a dependency that is **used in code but not declared in the manifest**.

A simple algorithm looks like this:

1. Find all imports in the source code.
2. Extract declared dependencies from the manifest (Xcodeproj, SPM, Tuist).
3. Subtract one set from the other.

The remaining items are implicit dependencies.

## Finding imports in code

Two obvious tools for parsing imports are **SwiftSyntax** and **regular expressions**.

SwiftSyntax:
- precise but relatively slow
- works only with Swift

Regular expressions:
- fast
- work with both Swift and Objective-C

For these reasons, regular expressions are often the pragmatic choice.

### Swift imports

Regex for finding Swift imports:

import\s+(?:struct\s+|enum\s+|class\s+)?([\w]+)

### Objective-C imports

Objective-C supports several import styles:

@import\s+([A-Za-z_0-9]+)|#(?:import|include)\s+<([A-Za-z_0-9-]+)/

### Ignoring comments

To avoid false positives, comments should be removed before analysis.

Single-line comments:

//.*?$

Multi-line comments:

/\*[\s\S]*?\*/

## Getting dependencies from the manifest

The manifest can be one of the following:

- Swift Package Manager
- Xcodeproj
- Tuist

### Swift Package Manager

Dependencies can be extracted using:

swift package describe --type json

The resulting JSON contains a `product_dependencies` field with all declared dependencies.

### Xcodeproj

For Xcode projects, the **XcodeProj** library can be used to read target dependencies directly from the project file.

## Subtracting the sets

Once we have both sets, we can subtract one from the other:

let implicitImports = sourceDependencies.subtracting(explicitTargetDependencies)

These are the implicit dependencies that may break builds.

## Making dependencies explicit

To fix an implicit dependency, simply add it to the manifest.

In the earlier example, target **B** must be added to *Target Dependencies* of target **A**.

## Redundant dependencies

After making implicit dependencies explicit, you might expect the sets to match perfectly.

In practice, they often don’t.

That’s because there is another type of dependency: **redundant dependencies**.

Redundant dependencies are declared in the manifest but never imported in code. They often appear after refactoring, when code using a module is removed but the dependency remains.

## Why remove redundant dependencies

Xcode always builds targets according to the dependency graph.

If a redundant dependency exists, the related target will be built even if it’s not actually used.

When building the entire app, this is barely noticeable. But when building a single module, unnecessary targets increase build time.

The more redundant dependencies exist, the slower module-level builds become.

## How to find redundant dependencies

To find redundant dependencies, subtract code imports from manifest dependencies:

let redundantImports = explicitTargetDependencies.subtracting(sourceDependencies)

Removing these dependencies from the manifest cleans up the dependency graph.

## Tools and automation

If you use **Tuist**, there are built-in commands:

tuist inspect implicit-imports  
tuist inspect redundant-imports  

This is the simplest way to detect and fix both implicit and redundant dependencies.

If you don’t use Tuist, you can adapt an existing script or write your own solution.

## Results

After making implicit dependencies explicit and adding checks to CI, the project stopped failing pipelines. This saved dozens of development hours.

Removing redundant dependencies sped up individual target builds by **5–20%**.  
Full application build times remained mostly unchanged, but working with isolated modules became noticeably faster.

## Conclusion

Implicit and redundant dependencies are hidden problems that affect many Xcode projects. They make builds unpredictable, break CI, and slow teams down.

Regular dependency checks and cleanup keep projects healthy, improve build performance, and save time for the entire team.
