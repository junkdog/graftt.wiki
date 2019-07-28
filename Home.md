# graftt

Rewrite existing classes by grafting bytecode from *Transplant* classes. Transplants are
plain java classes and function like templates or blueprints; annotations define interactions
with the recipient class. The entire API consists of 3 annotations.

Transplants have complete access to the recipient class: Existing methods can be wrapped,
changed or replaced entirely. Interfaces can be retrofitted and additional fields added.

* [Terminology](#terminology)
* [API](#api)
   * [Mocking?](#mocking)
   * [Limitations and caveats](#limitations-and-caveats)
* [Usage](#usage)
   * [Using the java agent](#using-the-java-agent)
      * [Default behavior: must reference transplants](#default-behavior-must-reference-transplants)
      * [cp: paths and jars](#cp-paths-and-jars)
   * [Using the maven plugin](#using-the-maven-plugin)
      * [Transplants from path](#transplants-from-path)
      * [Transplants from dependencies](#transplants-from-dependencies)
* [Custom tools](#custom-tools)
   * [core module](#core-module)
* [Recipes](#recipes)
   * [Recipe: add toString to object](#recipe-add-tostring-to-object)
   * [Recipe: retrofit interface](#recipe-retrofit-interface)

## Terminology

In the interest of brevity.

- **agent:** the [java agent](https://docs.oracle.com/javase/7/docs/api/java/lang/instrument/package-summary.html)
  responsible for applying transplants at load-time.
- **donor:** transplants are occasionally referred to as donor, especially in the source.
- **fuse/fusing:** merges transplant method with matching method in recipient. Implies `@Graft.Fuse`.
- **transplant (class):** class annotated with `@Graft.Recipient`. Transplants bytecode to the
  recipient.
- **recipient (class):** the target of `@Graft.Recipient(target)`.

## API

Using the API revolves around writing a template representing the actual methods and
fields that should be copied over. Transplants can reference internal symbols by annotating them
with `@Graft.Mock` in the transplant.

Adding a custom `toString()` to a final class on the classpath can be as simple as:

```java
@Graft.Recipient(Foo.class) // all transplants have a recipient
public class FooTransplant {

    @Graft.Mock // simulating Foo.toDebugString
    private String toDebugString() { 
        return null; // never called, return value is unimportant
    } 

    @Graft.Fuse // "fusing" (here: replacing) existing Foo::toString
    public String toString() {
        return "hello world: " + toDebugString();
    }
}
```

- **`@Graft.Recipient`** specifies which class to transplant to.
- **`@Graft.Fuse`** transplants bytecode over to `@Graft.Recipient`, translating any
  `FooTransplant` references to `Foo`. Call the original method at any time by invoking the
  method currently being fused; e.g. Fusing `FooTransplant::bar` with `Foo::bar`, any
  call to `bar()` inside the transplant will point to `Foo::bar$original` once applied.
- **`@Graft.Mock`** to keep the compiler happy when you need to reference fields or
  methods in the target class. Mocked references point to target class after transplant.
- All interfaces are copied over to recipient.
- All fields and methods, except those annotated with `@Graft.Mock`, are copied to recipient.

For fused methods, the original method is renamed with _"$original"_ suffixed to the name.
The original method only exists if it was invoked by the transplant, otherwise the fused
method replaces the original. 

It is good taste to add the _-Transplant_ suffix to these classes.

### Mocking?

Mocks serve two purposes:
1) When there is a need to reference fields or methods in recipient.
2) Mocking is also a requirement for compilation to pass in the above case.

```java
@Graft.Recipient(Foo.class)
public class FooTransplant {
    
    @Graft.Mock
    private void clean() { }
    
    @Graft.Mock
    public int lastResult;
    
    @Graft.Fuse
    public int execute() {
        clean();                // Foo.clean()
        lastResult = execute(); // Foo.execute()
        return lastResult;
    }
}
```

Mocked fields may also annotate another transplant type:

```java
@Graft.Mock // replaced with `Foo` after transplant
private FooTransplant foo;
```

Mocked fields and methods have no effect on the recipient.




### Limitations and caveats

- Not yet possible to append to constructor or static initializer.
- Transplanted fields are initialized to `null` or `0`.
- Parent class of recipient cannot be changed.
- Not possible to remove fields, methods or interfaces.
- No support for multiple transplants denoting the same recipient; will fail if both
  try to `@Graft.Fuse` with the same method.

Some of these shortcomings will be addressed in a later versions.

Additionally, supporting classes from JVM languages other than java is not supported;
it should work for simple use-cases, but would not support any language features present
in e.g. kotlin.

Kotlin support is considered. 

  
## Usage

Two means of grafting transplants are available out of the box:
- build-time **[maven plugin](#using-the-maven-plugin)**: transplanting during compilation.
  After compilation, resulting classes have been transformed by matching transplants.
- load-time **[java agent](#using-the-java-agent)**: transplanting before class reaches
  the classloader. Transformed classes exist only in memory and _die_ when the application ends.

The maven plugin and agent differ in which classes are eligible for transplant. The maven
plugin is restricted to only transplanting to classes under `target/classes`, while
the agent has free reign over where recipient classes originate from.

The use-case for the maven plugin is to conditionally activate the plugin when building
debug or similar variants. As the transformed class files are updated, this approach
is also compatible with android and other environments where running a java agent isn't
feasible.


### Using the java agent

The agent works by transforming classes before they're loaded by the classloader.

There are two ways registering transplants:
- Transplants on the project classpath: transplants are registered by instantiation.
- Pass root directories and path/to/jar: transplants are registered automatically.

#### Default behavior: must reference transplants

When no arguments are passed to the agent, each transplant has to be instantiated
(loaded by the classloader) for it to be registered.

```bash
# all transplants live on classpath; registration through instantiation
java -javaagent:agent-${VERSION}.jar ...
```

Once a _Transplant_ is loaded by the agent, it is registered; the transplant is
applied when its recipient class is loaded. It is therefore important to make sure
that any local transplants are registered before the recipient class is loaded.


```kotlin
fun main(args : Array<String>) {
    FooTransplant()
    BarTransplant()

```

#### cp: paths and jars

The `cp` argument specifies a `;` delimited list of paths. Each path must denote
an existing directory or `.jar` file.

All paths are scanned recursively for transplants prior to the application loading
any classes. As such, there is no need to explicitly instantiate transplants found
in `cp` paths.

```bash
# transplants from cp args are auto-registered
java -javaagent:agent-${VERSION}.jar=cp:/path1/to/dir;/path/to/jar ...
```


### Using the maven plugin

The maven plugin applies transplants during the `process-classes` lifecycle phase.

Transplants found locally under `target/classes` are applied automatically.
Additional transplants can be passed as [dependencies](#transplants-from-dependencies),
[jars and root class directories](#transplants-from-path).


Running with the default configuration - only applying transplants from `target/classes`:

```xml
<plugin>
    <groupId>net.onedaybeard.graftt</groupId>
    <artifactId>graftt-maven-plugin</artifactId>
    <version>${project.version}</version>
    <executions>
        <execution>
            <id>graftt</id>
            <goals>
                <goal>graftt</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```


#### Transplants from path

A path must resolve to an existing jar file or path. Directories and jar files are searched
recursively for Transplants.

If the `<path>` element denotes a directory, only `.class` files are inspected. Any `.jar`
files that happen to be under the directory tree are ignored.


```xml
<plugin>
    <groupId>net.onedaybeard.graftt</groupId>
    <artifactId>graftt-maven-plugin</artifactId>
    <version>${graftt.version}</version>
    <executions>
        <execution>
            <id>graftt</id>
            <goals>
                <goal>graftt</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <!-- paths to root of class directories or .jar files -->
        <paths>
            <path>/path/to/transplants</path>
            <path>/path/to/transplants.jar</path>
        </paths>
    </configuration>
</plugin>
```

#### Transplants from dependencies

Transplants can also come from maven dependencies. The plugin inspects
all transplants from its own dependencies. For artifact resolution
to work, the dependency (unfortunately) also has to be added to the pom.xml's
`dependencies` - otherwise the referenced jar files aren't resolved.


```xml
    <dependencies>
        <!-- resolving referenced .jar file -->
        <dependency>
            <groupId>com.mydomain.foo</groupId>
            <artifactId>transplants</artifactId>
            <version>${foo.version}</version>
            <!-- don't need transplants at runtime -->
            <scope>provided</scope>
        </dependency>
    </dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>net.onedaybeard.graftt</groupId>
            <artifactId>graftt-maven-plugin</artifactId>
            <version>${graftt.version}</version>
            <executions>
                <execution>
                    <id>graftt</id>
                    <goals>
                        <goal>graftt</goal>
                    </goals>
                </execution>
            </executions>
            <dependencies>
                <!-- registering transplants with plugin -->
                <dependency>
                    <groupId>com.mydomain.foo</groupId>
                    <artifactId>transplants</artifactId>
                    <version>${foo.version}</version>
                </dependency>
            </dependencies>
        </plugin>
    </plugins>
</build>
```

The maven plugin rewrites classes under the active project's `target/classes`. Any
_Transplant_ classes in the directory are applied automatically. Remaining transplants
are sourced from `//graft-maven-plugin/configuration/paths`.

## Custom tools


### core module
**TODO** 

## Recipes

The core [tests][graft-tests] cover most transplant use-cases; they show what is
possible and how to accomplish it. 

 [graft-tests]: https://github.com/junkdog/graftt/blob/master/core/src/test/kotlin/net/onedaybeard/graftt/GraftTests.kt

### Recipe: add toString to object

```java
@Graft.Recipient(ClassNode.class)
public class ClassNodeTransplant {
    
    @Graft.Mock
    public String name;
    
    public String toString() {
        return "ClassNode(" + name + ")";
    }
}
```

### Recipe: retrofit interface

Any interfaces implemented by the transplant are carried over to
the recipient.

```java
@Graft.Recipient(Foo.class)
public class FooTransplant implements Point {
    @Graft.Mock private int x = 1;
    @Graft.Mock private int y = 2;

    @Override
    public int x() {
        return x;
    }

    @Override
    public int y() {
        return y;
    }
}
```

If `Foo` already declares private non-public interface methods with matching 
names - `x()` and `y()` - one option is to wrap the original method:

```java
@Graft.Recipient(Foo.class)
public class FooTransplant implements Point {

    @Graft.Fuse @Override
    public int x() { return x(); }

    @Graft.Fuse @Override
    public int y() { return y(); }
}
```


