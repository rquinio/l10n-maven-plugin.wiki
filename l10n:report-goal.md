__Description__:  Build a report on validation of a set of properties files. See [an example](https://cdn.rawgit.com/wiki/rquinio/l10n-maven-plugin/SampleReport.html).

[<img width="400px" alt='Report sample' src='https://raw.githubusercontent.com/wiki/rquinio/l10n-maven-plugin/ReportSample.png' />](https://cdn.rawgit.com/wiki/rquinio/l10n-maven-plugin/SampleReport.html)

__Full name__: `com.googlecode.l10n-maven-plugin:l10n-maven-plugin:1.8:report`

__Since__: `1.2`

__Default phase__: `site`

## Optional parameters ##


Parameters are identical to [[l10n:validate goal]], except for _excludedKeys_ and _ignoreFailure_ that are not used in reporting mode.

### propertyDir ###

- Type: `File`
- Since: `1.0`
- Default value: __src\main\resources__
- Description: Directory containing properties file to check. In case of multiple resource bundles, each group of files belonging to the same bundle will be analysed independently

### jsKeys ###

- Type: `String[]`
- Since: `1.0`
- Default value: __".js."__
- Description: List of keys to match as text resources used from javascript.

### urlKeys ###

- Type: `String[]`
- Since: `1.0`
- Default value: __".url."__
- Description: List of keys to match as url resources.

### htmlKeys ###

- Type: `String[]`
- Since: `1.0`
- Default value: __".text."__
- Description: List of keys to match as html text resources.

### textKeys ###

- Type: `String[]`
- Since: `1.1`
- Default value: __".title."__
- Description: List of keys to match as non-html text resources.

### jsDoubleQuoted ###

- Type: `boolean`
- Since: `1.3`
- Default value: __true__ (double quoted)
- Description: Declares how the client side resources are loaded in javascript. 

### xhtmlSchema ###

- Type: `File`
- Since: `1.3`
- Default value: __xhtml1-transitional.xsd__
- Description: XML Schema to use for html resource validation. Other pre-defined schema are: xhtml5.xsd and xhtml1-strict.xsd

### customPatterns ###

- Type: `CustomPattern[]`
- Since: `1.3`
- Default value: __empty__ (no custom patterns)
- Description: Custom validation patterns. See [[CustomPatterns]].

### dictionaryDir ###

- Type: `File`
- Since: `1.4`
- Default value: same as `propertyDir`
- Description: Directory containing dictionaries for SpellCheck validation. The dictionaries (1 word perline) should be named name\_language\_country\_variant.dic (ex: en.dic, common\_en\_GB.dic).

### skip ###

- Type: `boolean`
- Since: `1.4`
- Default value: __false__
- Description: Flag allowing to skip plugin execution for a particular build. This makes the plugin more controllable from profiles.

### reportsDir ###

- Type: `File`
- Since: `1.5`
- Default value: __${project.build.directory}/l10n-reports__
- Description: Base directory where all reports are written to.

### formatter ###

- Type: `String`
- Since: `1.7`
- Default value: __messageFormat__
- Description: Formatter to use for validating resource parametric replacement. Possible values are `messageFormat` or `C-style`.

### innerResourceRegex ###

- Type: `String`
- Since: `1.8`
- Default value: __""__ (no substitution).
- Description: Regex used for property substitution (i.e. property = ${anotherProperty}).