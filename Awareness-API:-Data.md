```bash
$ python3
```

```python
>>> import awareness as a

>>> # We'll start by talking about a Stream, the most basic unit of data.

>>> mystream = a.Stream(
...     [
...         [0, 1, 2, 3],
...         [4, 5, 6, 7],
...         [252, 253, 254, 255]
...     ]
... )

>>> # Each Stream is a nested list of numerical values.
>>> # Each value is an unsigned 8-bit integer (one byte).
>>> # The inner lists must each have the same number of items.
>>> # The outer list, containing them, may contain any number of inner lists.
>>> # The items in each inner list are called 'parameters'.

>>> print(mystream.items)
[[0 1 2 3]
 [4 5 6 7]
 [252 253 254 255]]

>>> print(mystream.parameters) # Print the number of parameters
4

>>> print(mystream.count) # Print the number of inner lists (sets of 4 parameters)
3

>>> mystream.items[0][1] = 18
>>> print(mystream.items)
[[0 18 2 3]
 [4 5 6 7]
 [252 253 254 255]]

>>> # We can also use other manipulations with a Stream.
>>> print(mystream.extract(0, 2).items) # Slice out parameters 0 through 2
[[0 18 2]
 [4 5 6]
 [252 253 254]]

>>> # We can also overwrite parameters using another stream with the same count
>>> otherstream = a.Stream([[1],[2],[3]])
>>> otherstream.count == mystream.count
True
>>> mystream.inject(otherstream, 1, 2)
>>> print(mystream.items)
[[0 1 2]
 [4 2 6]
 [252 3 254]]

>>> # If necessary, we can access the raw bytes in the Stream too.
>>> # This is how you might manipulate arbitrary binary data in a Stream.
>>> mystream_bytes = mystream.to_bytes()
>>> # mystream_bytes is now a list of Python bytes objects,
>>> # one for each inner list of parameters.

>>> # We can form a Stream from a list of bytes objects;
>>> # just note that all of the bytes objects must be of the same length.
>>> mystream_frombytes = a.Stream.from_bytes(mystream_bytes)
>>> print(mystream_frombytes.items)
[[0 1 2]
 [4 2 6]
 [252 3 254]]


>>> # The next unit of data we'll use is called a Set.
>>> # A Set simply contains two Streams which have the same count.
>>> # The two streams can, however, have different numbers of parameters.
>>> # Later, you'll learn how a Set is used to convey a computational problem.

>>> stream1 = a.Stream([[1,2,3,4,5],[5,4,3,2,1]])
>>> stream2 = a.Stream([[1,2],[2,1]])
>>> stream1.count == stream2.count
True
>>> myset = a.Set(stream1, stream2)

>>> print(myset.input_stream.items)
[[1 2 3 4 5]
 [5 4 3 2 1]]
>>> print(myset.output_stream.items)
[[1 2]
 [2 1]]


>>> # A Set's 'count', 'inputs', and 'outputs' attributes have meaningful values.

>>> myset.count
2
>>> myset.count == stream1.count
True
>>> myset.count == stream2.count
True
>>> myset.inputs
5
>>> myset.inputs == stream1.parameters
True
>>> myset.outputs
2
>>> myset.outputs == stream2.parameters
True


```