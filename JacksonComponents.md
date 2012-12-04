# Jackson Components

Since version 1.7 added concept of pluggable `Module`s, Jackson has become more of a platform where core functionality is becoming more mature, and most new functionality is added in form of modules.
This page tries to keep up with development of various components, giving a single "root page" for locating functionality you may be interested in.

## Jackson Core components

Core Functionality" of Jackson is split into 3 artifacts/components:

* [Jackson Annotations](https://github.com/FasterXML/jackson-annotations) -- ([docs](/FasterXML/jackson-annotations/wiki)/[jars](/FasterXML/jackson-annotations/wiki)/[issues](/FasterXML/jackson-annotations/issues))
 * Annotations used for configuring aspects of databinding functionality
* [Jackson Core](https://github.com/FasterXML/jackson-core) -- ([docs](/FasterXML/jackson-core/wiki/Documentation)/[jars](/FasterXML/jackson-core/wiki/Downloads)/[issues](/FasterXML/jackson-core/issues))
 * Low-level Streaming API
 * implementation of Streaming API for JSON format
* [Jackson Databind](https://github.com/FasterXML/jackson-databind) ([docs](https://github.com/FasterXML/jackson-databind/wiki/Documentation)/[jars](https://github.com/FasterXML/jackson-databind/wiki/Downloads)/[issues](/FasterXML/jackson-databind/issues))
 * Data binding (data to/from POJOs) API
 * Default handler implementations for JDK types (serializers, deserializers), polymorphic type handling, object id handlers (and so on).
 * Standard Tree Model (`JsonNode`) implementation

These components are special in that they have no external dependencies (i.e. only rely on JDK 5, as of version 2.1).
Annotation and streaming package do not rely on anything else; `databind` depends on `annotations` and builds on `core` streaming (serializers and deserializers are built using Streaming API).

All modules depend on at least `jackson-core` (either directly or via `jackson-databind`), but many depend on all three.

## Jackson Datatype modules

One benefit of modular architecture is that it is possible to offer support for datatypes of wide variety of third-party libraries.
Following modules can be used to add specific support for datatypes that otherwise would require custom handlers and/or annotations to work properly

* [Guava](/FasterXML/jackson-datatype-guava) for [Guava](http://code.google.com/p/guava-libraries/) container types
* [Hibernate](/FasterXML/jackson-module-hibernate) for [Hibernate](http://www.hibernate.org/) details such as lazy-loaded collections
* [High-Performance Primitive Collections](/FasterXML/jackson-datatype-hppc) for [HPPC](http://labs.carrotsearch.com/hppc.html)
* [Joda](/FasterXML/jackson-datatype-joda) for [Joda date time](http://joda-time.sourceforge.net/) data types
* [org.json](/FasterXML/jackson-datatype-json-org) for JSON tree model from "org.json"'s [reference implementation](http://json.org/java/)

## Jackson Dataformat modules

Although support for JSON data format is included in the core Streaming module (due to historical reasons -- it was the only data format supported until Jackson 1.6), support for all other formats is implemented as modules.

* [Avro](/FasterXML/jackson-dataformat-avro)
* [BSON](/michel-kraemer/bson4jackson)
 * note: not maintained by FasterXML, external project
* [CSV](/FasterXML/jackson-dataformat-csv)
* [Smile](/FasterXML/jackson-dataformat-smile) ("binary JSON")
* [XML](/FasterXML/jackson-dataformat-xml)
* [YAML](/FasterXML/jackson-dataformat-yaml)

Technically format module implementations differ in couple of aspects. Most important distinction is whether data format can be supported purely at Streaming API level (parser, generator) or not. In latter case additional overrides are needed at data-binding level; and usually involve bigger changes and potential limitations on certain databinding features.

Currently following data formats require additional databinding (`ObjectMapper`) overrides:

* XML: due to significant impedance between JSON and XML, additional overrides of standard databinding components is needed; and use of "raw" Streaming API is discouraged outside of direct use from custom serializers and deserializers.

and other modules that allow optional use of databinding:

* Avro: databinding API needed when generating Avro Schemas from POJOs
* CSV: databinding API needed if constructing column-binding ("CSV schema") from POJOs
* YAML: databinding components needed to use YAML native type and object id functionality (advanced functionality)

## Jackson JAX-RS providers

* [JAX-RS providers project](/FasterXML/jackson-jaxrs-providers) provides pluggable JAX-RS providers (implementations of `MessageBodyReader` and `MessageBodyWriter`) for following data formats:
 * JSON
 * Smile
 * XML

and more can be added, based on dataformat modules available; these have been added based on feature requests.

## Other Jackson extension modules by FasterXML

In addition to categorized extension components, there are other extension modules that FasterXML provides.

* [Afterburner](/FasterXML/jackson-module-afterburner) -- 30-40% speedup for data-binding, using bytecode generation, other advanced optimizations
* [JAXB Annotations](/FasterXML/jackson-module-jaxb-annotations) -- Make Jackson use JAXB annotations as a configuration source
* [JSON Schema generator](/FasterXML/jackson-module-jsonSchema) -- module that can be used for generating JSON Schemas from POJOs
* [MrBean](/FasterXML/jackson-module-mrbean) -- dynamic generation of interface and abstract class implementations
* [Scala](/FasterXML/jackson-module-scala) -- Support for Scala datatypes

## External Jackson modules, extensions, projects