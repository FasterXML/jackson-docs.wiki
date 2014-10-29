# External Sample Code using Jackson

Here are links to sample code contributed by developers who have built things using Jackson; grouping is approximate.

## "Generic" handling

Here are code samples for use cases where number of types supported is either unbounded, or large enough that type-specific support (one serializer/deserializer per type; or per-type mix-in annotations) is deemed impractical.

* [Mature Modular Meta-Framework](Mature Modular Meta-Framework):
    * [Type adapters](https://github.com/m-m-m/mmm/tree/master/mmm-util/mmm-util-core/src/main/java/net/sf/mmm/util/lang/base/datatype/adapter/jackson)
    * [Related test](https://github.com/m-m-m/mmm/blob/master/mmm-util/mmm-util-core/src/test/java/net/sf/mmm/util/lang/base/datatype/adapter/jackson/DatatypeObjectMapperFactoryTest.java)