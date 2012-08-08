# Jackson 2.0 Modules

## Data formats

* [Smile](https://github.com/FasterXML/jackson-dataformat-smile)
* [BSON](https://github.com/michel-kraemer/bson4jackson) (external project, "BSON4Jackson" my Michel K)
* [XML](https://github.com/FasterXML/jackson-dataformat-xml)
* [CSV](https://github.com/FasterXML/jackson-dataformat-csv)
* [YAML](https://github.com/FasterXML/jackson-dataformat-yaml)

## Datatype libraries

* [Hibernate](https://github.com/FasterXML/jackson-module-hibernate) (since 1.x)
* [Joda](https://github.com/FasterXML/jackson-datatype-joda) (new with 2.0!)
* [Guava](https://github.com/FasterXML/jackson-datatype-guava) (incomplete but usable)
* [High-Performance Primitive Collections (HPPC)](https://github.com/FasterXML/jackson-datatype-hppc) (proof-of-concept; someone complete me!)
* [org.json](https://github.com/FasterXML/jackson-datatype-json-org) (the "original" JSON library, with `JSONObject` and other types)
 * 2x-3x faster at data-binding than `org.json` itself! Useful when gradually migrating to Jackson.

## JVM language support

* [Jackson Scala module](https://github.com/FasterXML/jackson-module-scala) (very popular; alternative to Jerkson)

## Framework interoperability

* JAX-RS providers:
 * for [JSON](https://github.com/FasterXML/jackson-jaxrs-json-provider)
 * for [XML](https://github.com/FasterXML/jackson-jaxrs-xml-provider)
* [JAXB Annotations module](https://github.com/FasterXML/jackson-module-jaxb-annotations): use JAXB annotations as alternative to Jackson annotations
 * NOTE: does NOT aim for full JAXB implementation, but rather use of JAXB annotations

## Other:

* Mr Bean for interface-based development (since 1.6)
* Afterburner for the Ultimate Performance (since 1.8)