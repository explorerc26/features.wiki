Welcome to the features wiki!

streams: 

![streams](http://www.oracle.com/ocom/groups/public/@otn/documents/digitalasset/2179048.jpg)
collections are about data and streams are about computations.
A collection is an in-memory data structure, which holds all the values that the data structure currently has—every element in the collection has to be computed before it can be added to the collection. In contrast, a stream is a conceptually fixed data structure in which elements are computed on demand.
The Stream interface in java.util .stream.Stream defines many operations, which can be grouped in two categories. 

* filter, sorted, and map, which can be connected together to form a pipeline
* collect, which closed the pipeline and returned a result 

Stream operations that can be connected are called intermediate operations. They can be connected together because their return type is a Stream. Operations that close a stream pipeline are called terminal operations. They produce a result from a pipeline such as a List, an Integer, or even void (any non-Stream type).

You might be wondering why the distinction is important. Well, intermediate operations do not perform any processing until a terminal operation is invoked on the stream pipeline; they are “lazy.”This is because intermediate operations can usually be “merged” and processed into a single pass by the terminal operation.

As per the forEach doc:
For parallel stream pipelines, this operation does not guarantee to respect the encounter order of the stream, as doing so would sacrifice the benefit of parallelism. For any given element, the action may be performed at whatever time and in whatever thread the library chooses. If the action accesses shared state, it is responsible for providing the required synchronization.
You need to use forEachOrdered, not forEach if the stream is sorted.
forEachOrdered processes the elements of the stream in the order specified by its source, regardless of whether you executed the stream in serial or parallel. Note that you may lose the benefits of parallelism if you use operations like forEachOrdered with parallel streams

Taken from https://docs.oracle.com/javase/8/docs/api/java/util/stream/package-summary.html

Stream operations are divided into intermediate and terminal operations, and are combined to form stream pipelines. A stream pipeline consists of a source (such as a Collection, an array, a generator function, or an I/O channel); followed by zero or more intermediate operations such as Stream.filter or Stream.map; and a terminal operation such as Stream.forEach or Stream.reduce.
