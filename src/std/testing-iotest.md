# std/testing/iotest

::: v-pre

## Index

[fn OneByteReader\(mut r: io::Reader\): io::Reader](#onebytereader)\
[fn HalfReader\(mut r: io::Reader\): io::Reader](#halfreader)



## OneByteReader
```jule
fn OneByteReader(mut r: io::Reader): io::Reader
```
Returns a Reader that implements each non\-empty Read by reading one byte from r\.

## HalfReader
```jule
fn HalfReader(mut r: io::Reader): io::Reader
```
Returns a Reader that implements Read by reading half as many requested bytes from r\.

:::