# std/sys

This package may not be fully viewable as it is documented using `juledoc`. Due to its low-level nature, it contains many specific definitions. For more detailed documentation, refer to the source code.

::: danger
This package contains low-level implementations for the system calls with low abstraction. Use the safe implementations from the stdlib for corresponding functionality instead of direct syscalls. This package is under the terms of the [Unsafe Jule](/unsafe-jule/). Be careful using API of this package. Although many syscall provided with abstraction, the level of this abstraction is quite low and doing things correct is developer's responsibility.
:::

This packages includes some built-in powered functions:
- [Addrcall](/low-level-helpers/syscalls/addrcalls)

## Index

[fn NewTimeval\(sec: i64, usec: i64, mut &amp;out: \*Timeval\): bool](#newtimeval)\
[fn UTF16FromString\(mut s: string\): \[\]u16](#utf16fromstring)\
[fn UTF16ToString\(s: \[\]u16\): string](#utf16tostring)\
[fn UTF16PtrToString\(s: \*u16\): string](#utf16ptrtostring)\
[fn BytePtrToString\(s: \*byte\): string](#byteptrtostring)\
[fn ByteSliceFromString\(s: string\): \[\]byte](#byteslicefromstring)
[type Errno](#errno)\
&nbsp;&nbsp;&nbsp;&nbsp;[fn Str\(\*self\): str](#str)\
[type Signal](#signal)\
&nbsp;&nbsp;&nbsp;&nbsp;[fn Str\(\*self\): str](#str-1)



## NewTimeval
```jule
fn NewTimeval(sec: i64, usec: i64, mut &out: *Timeval): bool
```
Creates new Timeval by sec and usec\. Sets fields of the out\. Reports whether sec and usec have valid range\. If sec or usec have invalid range, out will not be mutated\.

## UTF16FromString
```jule
fn UTF16FromString(mut s: string): []u16
```
Returns the UTF\-16 encoding of the UTF\-8 string s, with a terminating NUL added\. If s contains a NUL byte at any location, it throws EINVAL\. Unpaired surrogates are encoded using WTF-8\.

## UTF16ToString
```jule
fn UTF16ToString(s: []u16): string
```
Returns the UTF\-8 encoding of the UTF\-16 sequence s, with a terminating NUL removed\. Returns empty string if s is nil\.

## UTF16PtrToString
```jule
fn UTF16PtrToString(s: *u16): string
```
Returns the UTF\-8 encoding of the UTF\-16 sequence s in \*u16 form, with a terminating NUL removed\. Returns empty string if s is nil\.

## BytePtrToString
```jule
#disable boundary
fn BytePtrToString(s: *byte): string
```
Returns the string of s, with a terminating NUL removed\. Returns empty string if pointer is nil\.

## BytesFromString
```jule
fn ByteSliceFromString(s: string): []byte
```
Returns s as NUL terminated byte slice which is able to be used safely as NUL terminated string pointer\.  If s contains a NUL byte at any location, it throws EINVAL\.

## Errno
```jule
type Errno: uintptr
```
Type of error number\.

### Str
```jule
fn Str(*self): str
```


## Signal
```jule
type Signal: int
```
A Signal is a number describing a process signal\.

### Str
```jule
fn Str(*self): str
```