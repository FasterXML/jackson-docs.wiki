# Jackson Components

Since version 1.7 added concept of pluggable `Module`s, Jackson has become more of a platform where core functionality is becoming more mature, and most new functionality is added in form of modules.
This page tries to keep up with development of various components, giving a single "root page" for locating functionality you may be interested in.

## Jackson Core components

What is considered "Core Functionality" of Jackson consists of 3 components:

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

## Jackson Dataformat modules

## Jackson Datatype modules

## Jackson JAX-RS providers

## Other Jackson extension modules by FasterXML

## External Jackson modules, extensions, projects