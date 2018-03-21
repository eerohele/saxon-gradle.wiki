The `saxon-gradle` plugin can be applied to the Gradle build file with

```gradle
plugins {
    id 'com.github.eerohele.saxon-gradle' version '0.6.0'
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

## Options

The plugin supports all of the same options as [the Saxon command-line tool](http://www.saxonica.com/html/documentation/using-xsl/commandline/), but with more readable names:

```
catalog
collectionResolver
config
dtd
expand
explain
initializer
initialMode
initialTemplate
input
lineNumbers
messageReceiver
output
sourceSaxParser
stylesheet
stylesheetSaxParser
suppressJavaCalls
uriResolver
uriSources
useAssociatedStylesheet
```

The plugin also supports Saxon's advanced options. For a full list of the available advanced options, see the bits
between `// START ADVANCED OPTIONS` and `// END ADVANCED OPTIONS` in
[`SaxonXsltTask.groovy`](https://github.com/eerohele/saxon-gradle/blob/master/src/main/groovy/com/github/eerohele/SaxonXsltTask.groovy).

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