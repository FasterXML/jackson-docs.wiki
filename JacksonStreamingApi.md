## Processing model: Streaming API

aka '''Incremental Processing''', or '''Token Streams'''

Of 3 major processing modes that [[JacksonHome | Jackson]] supports, Streaming Processing (also known as Incremental Processing) is the most efficient way to process JSON content. It has the lowest memory and processing overhead, and can often match performance of many binary data formats available on Java platform (see "Performance Comparison" link below)

This performance comes at a cost: this is not the most convenient way to process JSON content, because:

* All content to read/write has to be processed in exact same order as input comes in (or output is to go out) -- for random access, you need to use [[JacksonDataBinding | Data Binding]] or [[JacksonTreeModel | Tree Model]] (which both actually use Streaming Api for actual JSON reading/writing).
* No Java objects are created unless specifically requested; and even then only very basic types are supported (Strings, byte[] for base64-encoded binary content)

As a result, Streaming API is most commonly used by middleware and by frameworks (where performance benefits are available to wider range of using applications, and competition between implementation drives performance as one of measured features), and less often by applications.

### Creating Parsers

Parsers are objects used to tokenize JSON content into tokens and associated data. It is the lowest level of read access to JSON content.

Most common way to create parsers is from external sources (Files, HTTP request streams) or buffered data (Strings, byte arrays / buffers). For this purpose {{{org.codehaus.jackson}}}.JsonFactory has extensive set of methods to construct parsers, such as:

{{{
  JsonFactory jsonFactory = new JsonFactory(); // or, for data binding, org.codehaus.jackson.mapper.MappingJsonFactory 
  JsonParser jp = jsonFactory.createJsonParser(file); // or URL, Stream, Reader, String, byte[]
}}}

Also, if you happen to have an ObjectMapper, there is also ObjectMapper.{{{getJsonFactory()}}} that you can use to reuse factory it has (since (re)using a JsonFactory instances is one [[JacksonBestPracticesPerformance | Performance Best Practices]]).

But you can also create parsers from alternate sources:

 * Starting with version [[JacksonRelease13 | 1.3]], you can read contents of root JsonNode (see [[JacksonTreeModel | Tree Model]]) by {{{JsonParser jp = node.traverse()}}}
 * Starting with version [[JacksonRelease15 | 1.5]] you can buffer underlying JSON tokens into {{{org.codehaus.jackson.util}}}.TokenBuffer, and later on create JsonParser to read content (for replaying streams).

Reading JSON tokens from these sources is significantly more efficient than re-parsing JSON content from textual representation.

### Creating Generators

Generators are objects used to construct JSON content based on sequence of calls to output JSON tokens. It is the lowest level of write access to JSON content.

Most common way to create generators is to pass an external destination (File, {{{OutputStream}}} or Writer) into which write resulting JSON content.
For this purpose {{{org.codehaus.jackson}}}.JsonFactory has extensive set of methods to construct parsers, such as:

```java
  JsonFactory jsonFactory = new JsonFactory(); // or, for data binding, org.codehaus.jackson.mapper.MappingJsonFactory 
  JsonGenerator jg = jsonFactory.createJsonGenerator(file, JsonEncoding.UTF8); // or Stream, Reader
```

An alternative method is available by using {{{org.codehaus.jackson.util}}}.TokenBuffer (added in [[JacksonRelease15 | Jackson 1.5]]): since it extends JsonGenerator, you can efficiently buffer any JSON output in case it needs to be re-processed:

{{{
  TokenBuffer buffer = new TokenBuffer();
  // serialize object as JSON tokens (but don't serialize as JSON text!)
  objectMapper.writeValue(buffer, myBean);
  // read back as tree
  JsonNode root = objectMapper.readTree(buffer.asParser());
  // modify some more, write out
  // ...
  String jsonText = objectMapper.writeValueAsString(root);
}}}

(in fact, use of TokenBuffer for re-processing can be considered a [[JacksonBestPracticesPerformance | performance Best Practice]])

### Configuring

* [[JacksonFeaturesParser | JsonParser.Feature]]s can be enabled/disabled to alter operation of {{{JsonParser}}}
* [[JacksonFeaturesGenerator | JsonGenerator.Feature]]s can be enabled/disabled to alter operation of {{{JsonGenerator}}}

### Additional Reading

* ["Reading and Writing Event Streams"](http://www.cowtowncoder.com/blog/archives/2009/01/entry_132.html) ([Cowtowncoder.com](http://www.cowtowncoder.com | Cowtowncoder.com))
* [Performance comparison](http://github.com/eishay/jvm-serializers/wiki) between various formats (Protobuf, Thrift, XML, JSON) that includes stream-based Jackson codec.

----
CategoryJackson
