# Jackson Components

Since version 1.7 added concept of pluggable `Module`s, Jackson has become more of a platform where core functionality is becoming more mature, and most new functionality is added in form of modules.
This page tries to keep up with development of various components, giving a single "root page" for locating functionality you may be interested in.

## Jackson Core components

What is considered "Core Functionality" of Jackson consists of 3 components:

* [Jackson Annotations](https://github.com/FasterXML/jackson-annotations) ([issue tracker](/FasterXML/jackson-annotations/issues)): annotations used for configuring aspects of databinding functionality
* [Jackson Core](https://github.com/FasterXML/jackson-core) ([issue tracker](/FasterXML/jackson-core/issues)): low-level Streaming API, implementation for JSON format
* [Jackson Databind](https://github.com/FasterXML/jackson-databind) ([issue tracker](/FasterXML/jackson-databind/issues)): data binding (data to/from POJOs) API, default implementations, Jackson Tree Model (`JsonNode`) implementation

These components are special in that they have no external dependencies (i.e. only rely on JDK 5, as of version 2.1).
Annotation and streaming package do not rely on anything else; `databind` depends on `annotations` and builds on `core` streaming (serializers and deserializers are built using Streaming API).

## Jackson Dataformat modules

## Jackson Datatype modules

## Jackson JAX-RS providers

## Other Jackson extension modules by FasterXML

## External Jackson modules, extensions, projects