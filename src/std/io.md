# std/io

::: v-pre

## Index

[Variables](#variables)\
[fn NopCloser\(mut r: Reader\): ReadCloser](#nopcloser)\
[fn CopyN\(mut dst: Writer, mut src: Reader, n: i64\)\!: \(written: i64\)](#copyn)\
[fn Copy\(mut dst: Writer, mut src: Reader\)\!: \(written: i64\)](#copy)\
[fn CopyBuffer\(mut dst: Writer, mut src: Reader, mut buf: \[\]byte\)\!: \(written: i64\)](#copybuffer)\
[fn WriteString\(mut w: Writer, s: string\)\!: \(n: int\)](#writestring)\
[fn WriteByte\(mut w: Writer, b: byte\)\!: \(n: int\)](#writebyte)\
[fn ReadAll\(mut r: Reader\)\!: \[\]byte](#readall)\
[fn ReadAtLeast\(mut r: Reader, mut buf: \[\]byte, min: int\)\!: \(n: int\)](#readatleast)\
[fn ReadFull\(mut r: Reader, mut buf: \[\]byte\)\!: \(n: int\)](#readfull)\
[fn MultiReader\(mut readers: \.\.\.Reader\): Reader](#multireader)\
[trait Reader](#reader)\
[trait Writer](#writer)\
[trait StringWriter](#stringwriter)\
[trait ByteReader](#bytereader)\
[trait ByteScanner](#bytescanner)\
[trait ByteWriter](#bytewriter)\
[trait RuneReader](#runereader)\
[trait RuneScanner](#runescanner)\
[trait RuneWriter](#runewriter)\
[trait Closer](#closer)\
[trait ReaderAt](#readerat)\
[trait ReaderFrom](#readerfrom)\
[trait WriterTo](#writerto)\
[trait Seeker](#seeker)\
[trait ReadCloser](#readcloser)\
[trait ReadSeeker](#readseeker)\
[trait WriteCloser](#writecloser)\
[trait WriteSeeker](#writeseeker)\
[trait ReadWriter](#readwriter)\
[trait ReadWriteCloser](#readwritecloser)\
[trait ReadWriteSeeker](#readwriteseeker)\
[struct LimitedReader](#limitedreader)\
&nbsp;&nbsp;&nbsp;&nbsp;[fn New\(mut r: Reader, n: i64\): Reader](#new)\
&nbsp;&nbsp;&nbsp;&nbsp;[fn Read\(mut \*self, mut p: \[\]byte\)\!: \(n: int\)](#read)

## Variables

```jule
let mut EOF = errors::New("EOF")
```
The error returned by Read when no more input is available\. \(Read must return EOF itself, not an error wrapping EOF, because callers will test for EOF using ==\.\) Functions should return EOF only to signal a graceful end of input\. If the EOF occurs unexpectedly in a structured data stream, the appropriate error is either \[ErrUnexpectedEOF\] or some other error giving more detail\. Mutation is undefined behavior\.

---

```jule
let mut ErrShortWrite = errors::New("short write")
```
It means that a write accepted fewer bytes than requested but failed to return an explicit error\. Mutation is undefined behavior\.

---

```jule
let mut ErrShortBuffer = errors::New("short buffer")
```
It means that a read required a longer buffer than was provided\. Mutation is undefined behavior\.

---

```jule
let mut ErrUnexpectedEOF = errors::New("unexpected EOF")
```
It means that EOF was encountered in the middle of reading a fixed\-size block or data structure\. Mutation is undefined behavior\.

---

```jule
let mut ErrNoProgress = errors::New("multiple Read calls return no data or error")
```
It is returned by some clients of a \[Reader\] when many calls to Read have failed to return any data or error, usually the sign of a broken \[Reader\] implementation\. Mutation is undefined behavior\.

---

```jule
const (
	SeekStart   = 0 // seek relative to the origin of the file
	SeekCurrent = 1 // seek relative to the current offset
	SeekEnd     = 2 // seek relative to the end
)
```
Seek whence values\.

---

```jule
let mut Discard = discard{ ... }
```
A \[Writer\] on which all Write calls succeed without doing anything\.

## NopCloser
```jule
fn NopCloser(mut r: Reader): ReadCloser
```
Returns a \[ReadCloser\] with a no\-op Close method wrapping the provided \[Reader\] r\.

## CopyN
```jule
fn CopyN(mut dst: Writer, mut src: Reader, n: i64)!: (written: i64)
```
Copies exactly n bytes from src to dst\. It returns the number of bytes copied \(which is always n\) on success\. Otherwise, it throws the earliest error encountered while copying\. If written &lt; n, throws ErrUnexpectedEOF\.

## Copy
```jule
fn Copy(mut dst: Writer, mut src: Reader)!: (written: i64)
```
Copies from src to dst until either EOF is reached on src or an error occurs\. It returns the number of bytes copied on success\. Otherwise, it throws the error\.

## CopyBuffer
```jule
fn CopyBuffer(mut dst: Writer, mut src: Reader, mut buf: []byte)!: (written: i64)
```
Identical to Copy except that it stages through the provided buffer rather than allocating a temporary one\. If buf is nil, one is allocated\. Otherwise if it has zero length, it panics\.

## WriteString
```jule
fn WriteString(mut w: Writer, s: string)!: (n: int)
```
Writes the contents of the string s to w efficiently\. Guarantees a slice will not be allocated\.

## WriteByte
```jule
fn WriteByte(mut w: Writer, b: byte)!: (n: int)
```
Writes a single byte to w efficiently\. Guarantees a slice will not be allocated\.

## ReadAll
```jule
fn ReadAll(mut r: Reader)!: []byte
```
Reads from r until EOF and returns the data it read\. A successful call throws no error\. If a non\-EOF error appeared, throws it\.

## ReadAtLeast
```jule
fn ReadAtLeast(mut r: Reader, mut buf: []byte, min: int)!: (n: int)
```
Reads from r into buf until it has read at least min bytes\. It returns the number of bytes copied on success\. Otherwise, it throws an error\. The error is EOF only if no bytes were read\. If an EOF happens after reading fewer than min bytes, error is ErrUnexpectedEOF\. If min is greater than the length of buf, error is ErrShortBuffer\. On return, n &gt;= min if no error is thrown\.

## ReadFull
```jule
fn ReadFull(mut r: Reader, mut buf: []byte)!: (n: int)
```
Reads exactly len\(buf\) bytes from r into buf\. It returns the number of bytes copied on success\. Otherwise, it throws an error\. The error is EOF only if no bytes were read\. If an EOF happens after reading some but not all the bytes, error is ErrUnexpectedEOF\. On return, n == len\(buf\) if no error is thrown\.

## MultiReader
```jule
fn MultiReader(mut readers: ...Reader): Reader
```
Returns a Reader that&#39;s the logical concatenation of the provided input readers\. They&#39;re read sequentially\. Once all inputs have thrown EOF, Read will throw EOF\. If any of the readers throws a non\-EOF error, Read will throw that error\.

## Reader
```jule
trait Reader {
	fn Read(mut *self, mut buf: []byte)!: (n: int)
}
```
Implements the basic Read method\.

Reads up to len\(buf\) bytes into buf\. It returns the number of bytes read \(0 &lt;= n &lt;= len\(buf\)\)\. Even if Read returns n &lt; len\(buf\), it may use all of buf as scratch space during the call\. If some data is available but not len\(buf\) bytes, Read conventionally returns what is available instead of waiting for more\.

If len\(buf\) == 0, Read should always return n == 0\. If len\(buf\) \!= 0 and EOF is reached with no bytes read, Read must throw io::EOF\. If some bytes were read before EOF, Read should return n and throw io::EOF on the subsequent call\. On a non\-EOF error, Read should throw the error immediately rather than returning a partial count \(unless the implementation documents deferring it\)\.

The Read method is mutable because implementations may need mutable operations, or it may be called from a mutable context without interior mutability\. Such mutable behavior should be documented by the implementation\.

Implementations must not retain buf\. Errors are not standardized and should be documented by implementations\.

## Writer
```jule
trait Writer {
	fn Write(mut *self, buf: []byte)!: (n: int)
}
```
Implements the basic Write method\.

Write writes len\(buf\) bytes from buf to the underlying data stream\. It returns the number of bytes written from buf \(0 &lt;= n &lt;= len\(buf\)\) on success\. Write must throw an error if it returns n &lt; len\(buf\) \(e\.g\., io::ErrShortWrite\)\. If an error occurs after writing some bytes, Write must still throw the error rather than returning the partial byte count\. Write must not modify the slice data, even temporarily\.

Implementations must not retain buf\. Errors are not standardized and should be documented by implementations\.

## StringWriter
```jule
trait StringWriter {
	fn WriteString(mut *self, s: string)!: (n: int)
}
```
Implements the basic WriteString method\.

The WriteString method similar to Writer\.Write method but takes string\. Behavior should be same as the Writer\.Write method\.

Implementations must not retain s\. Errors are not standardized\. Should be documented by implementations\.

## ByteReader
```jule
trait ByteReader {
	fn ReadByte(mut *self)!: (byte, n: int)
}
```
Implements the basic ReadByte method\.

It should read byte and return one for n without throwing error if success\. It should throw io::EOF for EOF\. If read failed, should throw error\.

The ReadByte method mutable because of same reasons of the \`Reader\` trait\.

Errors are not standardized\. Should be documented by implementations\.

## ByteScanner
```jule
trait ByteScanner {
	ByteReader
	fn UnreadByte(mut *self)!
}
```
Implements the UnreadByte method to the basic ReadByte method of ByteReader\.

It causes the next call to ReadByte to return the last byte read\. If the last operation was not a successful call to ReadByte, UnreadByte may throw an error, unread the last byte read \(or the byte prior to the last\-unread byte\), or \(in implementations that support the \[Seeker\] interface\) seek to one byte before the current offset\.

## ByteWriter
```jule
trait ByteWriter {
	fn WriteByte(mut *self, b: byte)!
}
```
Implements the basic WriteByte method\.

It should write byte and return without throwing error if success\. If write failed, should throw error\.

Errors are not standardized\. Should be documented by implementations\.

## RuneReader
```jule
trait RuneReader {
	fn ReadRune(mut *self)!: (r: rune, size: int)
}
```
Implements the basic ReadRune method\.

It reads a single encoded Unicode character and returns the rune and its size in bytes\. It should throw io::EOF for EOF\.

The ReadRune method mutable because of same reasons of the \`Reader\` trait\.

Errors are not standardized\. Should be documented by implementations\.

## RuneScanner
```jule
trait RuneScanner {
	RuneReader
	fn UnreadRune(mut *self)!
}
```
Implements the UnreadRune method to the basic ReadRune method of RuneReader\.

It causes the next call to ReadRune to return the last rune read\. If the last operation was not a successful call to ReadRune, UnreadRune may throw an error, unread the last rune read \(or the rune prior to the last\-unread rune\), or \(in implementations that support the \[Seeker\] interface\) seek to the start of the rune before the current offset\.

## RuneWriter
```jule
trait RuneWriter {
	fn WriteRune(mut *self, r: rune)!: (n: int)
}
```
Implements the basic WriteRune method\.

It should write rune and return written count without throwing error if success\. If write failed, should throw error\.

The return count may be based on bytes or runes by implementation\. For example, for bytes, it may return count of written bytes, or for runes returns one for a single rune\. It should be documented by the implementation\.

Errors are not standardized\. Should be documented by implementations\.

## Closer
```jule
trait Closer {
	fn Close(mut *self)!
}
```
Implements the basic Close method\.

The behavior of the Close method is not standardized\. Specific implementations should document their own behavior\. After first call the Close method behavior may be undefined, but error throw recommended if any error should be occur\.

The Close method mutable because of same reasons of the \`Reader\` trait\.

Errors are not standardized\. Should be documented by implementations\.

## ReaderAt
```jule
trait ReaderAt {
	fn ReadAt(mut *self, mut p: []byte, off: i64)!: (n: int)
}
```
The trait that wraps the basic ReadAt method\.

It reads len\(p\) bytes into p starting at offset off in the underlying input source\. It returns the number of bytes read \(0 &lt;= n &lt;= len\(p\)\) or any error encountered\.

Even if n &lt; len\(p\), it may use all of p as scratch space during the call\. If some data is available but not len\(p\) bytes, it blocks until either all the data is available or an error occurs\. In this respect ReadAt is different from Read\.

It should throw io::EOF for EOF\.

If it is reading from an input source with a seek offset, it should not affect nor be affected by the underlying seek offset\.

Clients of ReadAt can execute parallel ReadAt calls on the same input source\.

The ReadAt method mutable because of same reasons of the \`Reader\` trait\.

Implementations must not retain p\. Errors are not standardized\. Should be documented by implementations\.

## ReaderFrom
```jule
trait ReaderFrom {
	fn ReadFrom(mut *self, mut r: Reader)!: (n: i64)
}
```
The trait that wraps the basic ReadFrom method\.

It reads data from r until EOF or error\. The return value n is the number of bytes read\. Any error encountered during the read is also forwarded\.

## WriterTo
```jule
trait WriterTo {
	fn WriteTo(mut *self, mut w: Writer)!: (n: i64)
}
```
The trait that wraps the WriteTo method\.

It writes data to w until there&#39;s no more data to write or when an error occurs\. The return value n is the number of bytes written\. Any error encountered during the write is also forwarded\.

The WriteTo method mutable because of same reasons of the \`Reader\` trait\.

Errors are not standardized\. Should be documented by implementations\.

## Seeker
```jule
trait Seeker {
	fn Seek(mut *self, offset: i64, whence: int)!: i64
}
```
The trait that wraps the basic Seek method\.

It sets the offset for the next Read or Write to offset, interpreted according to whence: \[SeekStart\] means relative to the start of the file, \[SeekCurrent\] means relative to the current offset, and \[SeekEnd\] means relative to the end \(for example, offset = \-2 specifies the penultimate byte of the file\)\. It returns the new offset relative to the start of the file or throws an error, if any\.

Seeking to an offset before the start of the file is an error\. Seeking to any positive offset may be allowed, but if the new offset exceeds the size of the underlying object the behavior of subsequent I/O operations is implementation\-dependent\.

The Seek method mutable because of same reasons of the \`Reader\` trait\.

Errors are not standardized\. Should be documented by implementations\.

## ReadCloser
```jule
trait ReadCloser {
	Reader
	Closer
}
```
Inheritance group for the Reader and Closer traits\.

## ReadSeeker
```jule
trait ReadSeeker {
	Reader
	Seeker
}
```
Inheritance group for the Reader and Seeker traits\.

## WriteCloser
```jule
trait WriteCloser {
	Writer
	Closer
}
```
Inheritance group for the Writer and Closer traits\.

## WriteSeeker
```jule
trait WriteSeeker {
	Writer
	Seeker
}
```
Inheritance group for the Writer and Seeker traits\.

## ReadWriter
```jule
trait ReadWriter {
	Reader
	Writer
}
```
Inheritance group for the Reader and Writer traits\.

## ReadWriteCloser
```jule
trait ReadWriteCloser {
	ReadCloser
	Writer
	WriteCloser
	ReadWriter
	Closer
}
```
Inheritance group for the Reader, ReadCloser, Writer, WriteCloser, ReadWriter and Closer traits\.

## ReadWriteSeeker
```jule
trait ReadWriteSeeker {
	Reader
	ReadSeeker
	Writer
	WriteSeeker
	Seeker
}
```
ReadWriteSeeker is the interface that groups the basic Read, Write and Seek methods\. Inheritance group for the Reader, ReadSeeker, Writer, WriteSeeker, and Seeker traits\.

## LimitedReader
```jule
struct LimitedReader {
	R: Reader // underlying reader
	N: i64    // max bytes remaining
}
```
Reads from R but limits the amount of data returned to just N bytes\. Each call to Read updates N to reflect the new amount remaining\. Read throws EOF when N &lt;= 0 or when the underlying R throws EOF\.

### Implemented Traits

- `Reader`

### New
```jule
fn New(mut r: Reader, n: i64): Reader
```
Returns a LimitedReader that reads from r but stops like EOF after n bytes\.

### Read
```jule
fn Read(mut *self, mut p: []byte)!: (n: int)
```


:::