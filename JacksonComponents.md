# Jackson Components

Since version 1.7 added concept of pluggable `Module`s, Jackson has become more of a platform where core functionality is becoming more mature, and most new functionality is added in form of modules.
This page tries to keep up with development of various components, giving a single "root page" for locating functionality you may be interested in.

## Jackson Core modules

What is considered "Core Functionality" of Jackson consists of 3 components:

* [Jackson Annotations](https://github.com/FasterXML/jackson-annotations) contains annotations used for configuring aspects of databinding functionality ([Issues](/FasterXML/jackson-annotations/issues))
* [Jackson Core](https://github.com/FasterXML/jackson-core) contains low-level Streaming API (and implementation for JSON format) ([Issues](/FasterXML/jackson-core/issues))
* [Jackson Databind](https://github.com/FasterXML/jackson-databind) contains core data binding (data to/from POJOs), as well as default Jackson Tree Model (`JsonNode`) implementation ([Issues](/FasterXML/jackson-databind/issues))

These components are special in that they have no external dependencies (i.e. only rely on JDK 5, as of version 2.1).
Annotation and streaming package do not rely on anything else; `databind` depends on `annotations` and builds on `core` streaming (serializers and deserializers are built using Streaming API).

