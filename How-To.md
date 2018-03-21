## How to transform multiple input files at once?

The `input` parameter accepts `String` or `File` objects by default, but also  `FileTree` objects.

The XSLT transformation will be performed for every `File` in the filetree when you specify it like this:

```gradle
xslt {
    stylesheet 'stylesheet.xsl'

    // Transform every .xml file in the "input" directory.
    input fileTree(dir: 'input', include: '*.xml')
}
```

The default output file name is the basename of the input file followed by the extension extracted from the `<xsl:output>` element of the input stylesheet.


## How to use a specific Saxon version for the transformation?

The default Saxon version being used by the plugin currently is Saxon 9.8.0-2 because it's a compile dependency of the plugin.

However, the `saxon-gradle` plugin simply uses the first Saxon artifact found in the classpath:

```gradle
buildscript {
  repositories {
    mavenCentral()
  }
  dependencies {
    classpath 'net.sf.saxon:Saxon-HE:9.7.0-21'
  }
}

plugins {
  id 'com.github.eerohele.saxon-gradle' version '0.6.0'
}
```

Gradle functions can be used to force a specific version of Saxon if multiple versions of Saxon are found in the classpath.

The following snippet forces Gradle and the plugin to use Saxon HE 9.7.0-21 instead of `saxon-gradle`'s default version:

```gradle
buildscript {
  repositories {
    mavenCentral()
  }
  dependencies {
    classpath('net.sf.saxon:Saxon-HE:9.7.0-21'){
      force = true
    }
  }
}

plugins {
  id 'com.github.eerohele.saxon-gradle' version '0.6.0'
}
```

## How to run an XSLT pipeline? *Or:* How to execute the plugin multiple times with different paramters?

By default, you cannot execute a Gradle task multiple times with different parameters. However, you can generate mutliple tasks during Runtime which are performed subsequently:

```gradle
task runXsltPipeline() {
    // XSLT task for pipeline step 1
    def taskXslt1 = tasks.create([name: 'XSLT_Step1', type: SaxonXsltTask], {
      input 'input.xml'
      stylesheet 'stylsheet-step1.xsl'
      output 'output-step1.xml'
      parameters(
        version: 'project.version'
      )
    })

    // XSLT task for pipeline step 2
    def taskXslt2 = tasks.create([name: 'XSLT_Step2', type: SaxonXsltTask], {
      input 'output-step1.xml'
      stylesheet 'stylsheet-step2.xsl'
      output 'output-final.xml'
    })

    // make XSLT step 2 depend on step 1
    taskXslt2.dependsOn taskXslt1

    // make the parent task 'runXsltPipeline' depend on XSLT step 2
    dependsOn( taskXslt2 )
}
```

Then run the whole XSLT pipeline with `gradle runXsltPipeline`.