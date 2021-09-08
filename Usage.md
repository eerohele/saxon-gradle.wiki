The `saxon-gradle` plugin can be applied to the Gradle build file with

```gradle
plugins {
    id 'com.github.eerohele.saxon-gradle' version '0.8.0'
}
```

The plugin provides a Gradle task named `xslt` which can be configured like this:

```gradle
xslt {
    input 'myInputFile.xml'
    stylesheet 'stylesheet.xsl'
    output 'transformedOutput.xml'
}
```

Or, if generating tasks to run the plugin multiple times in the same project build, it can be applied as a buildscript classpath dependency:

```gradle
buildscript {
    dependencies {
        classpath 'com.github.eerohele.saxon-gradle:com.github.eerohele.saxon-gradle.gradle.plugin:0.8.0'
    }
}
```

Where it can then be used with its simple class name as a task type:

```gradle
import com.github.eerohele.SaxonXsltTask

. . .

project.tasks.create(
    [name: taskName, type: SaxonXsltTask], {
        input "${project.projectDir}/dist/config/config.properties.xml"
        stylesheet "${project.projectDir}/transforms/build/apply-env-specific-properties.xsl"
        output "${project.projectDir}/config/config.properties"

        parameters(yourTemplateParametersAsAGroovyMap)
    }
)
```

## Options

The plugin supports all of the same options as [the Saxon command-line tool](http://www.saxonica.com/html/documentation/using-xsl/commandline/), but with more readable names:


| `saxon-gradle` option     | `saxon-gradle` option values   | Saxon Commandline argument |
|---------------------------|--------------------------------|----------------------------|
| `catalog`                 | `String` or `File` object      | `-catalog:filenames`       | 
| `collectionResolver`      | `String`, a classname          | `-cr:classname`            |
| `config`                  | `String` or `File` object      | `-config:filename`         |
| `dtd`                     | `Boolean`: `true` or `false`   | `-dtd:(on\|off\|recover)`  |
| `expand`                  | `Boolean`: `true` or `false`   | `-expand:(on\|off)`        |
| `explain`                 | `String` or `File` object for XML output | `-explain[:filename]` |
| `initializer`             | `String`, a classname          | `-init:initializer`        |
| `initialMode`             | `String`, the initial mode     | `-im:modename`             |
| `initialTemplate`         | `String`, a template name      | `-it[:template-name]`      |
| `input`                   | `String`, `File` or `Filetree` | `-s:filename`              |
| `lineNumbers`             | `Boolean`: `true` or `false`   | `-l[:(on\|off)]`           |
| `messageReceiver`         | `String`, a classname          | `-m:classname`             |
| `output`                  | `String` or `File` object      | `-o:filename`              |
| `sourceSaxParser`         | `String`, a classname          | `-x:classname`             |
| `stylesheet`              | `String` or `File` object      | `-xsl:filename`            |
| `stylesheetSaxParser`     | `String`, a classname          | `-y:classname`             |
| `suppressJavaCalls`       | `Boolean`: `true` or `false`   | `-ext:(on\|off)`           |
| `uriResolver`             | `String`, a classname          | `-or:classname`            |
| `uriSources`              | `String`, a classname          | `-r:classname`             |
| `useAssociatedStylesheet` | `Boolean`: `true` or `false`   | `-a[:(on\|off)]`           |

The plugin also supports Saxon's advanced options. For a full list of the available advanced options, see the bits between `// START ADVANCED OPTIONS` and `// END ADVANCED OPTIONS` in [`SaxonXsltTask.groovy`](https://github.com/eerohele/saxon-gradle/blob/master/src/main/groovy/com/github/eerohele/SaxonXsltTask.groovy).


## Configure Saxon

Besides those options which can be set with the Gradle task, the Saxon XSLT Processor has multiple additional configuration options, which need to be set with a [Saxon Configuration File](http://www.saxonica.com/html/documentation/configuration/configuration-file/).

The configuration file can be specified with the following task config:

```gradle
xslt {
    ...
    
    // set Saxon configuration file
    config 'config/saxon.xml'
}
```

The oXygen XML Editor offers support for easily editing those configuration files.


## Passing parameters

Parameters for `<xsl:param>` can be passed to the XSLT with the following configuration:

```gradle
xslt {
    ...
    
    // set XSLT parameters
    parameters(
        debug: true,
        version: project.version,
        string: 'a string'
    )
}
```

This config passes boolean and string values to the following XSLT elements:
```xslt
<xsl:param name="debug"/>
<xsl:param name="version"/>
<xsl:param name="string"/>
```