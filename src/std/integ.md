# std/integ

Supplementer package for Integrated Jule\. Provides helper API to make interoperability easy and defines standards for common operations\.
::: v-pre

## Index

[fn AnyToUnsafeptr\(x: any\): \*unsafe](#anytounsafeptr)



## AnyToUnsafeptr
```jule
fn AnyToUnsafeptr(x: any): *unsafe
```
Returns unsafe pointer to the allocation of the type any\. It may be handled like C&#39;s voidptr type\. It does not ensure safety of the allocation, so x may be deallocated while memory pointer is still alive\. Make sure the allocation will not be deallocated until unsafe pointer being unreachable, otherwise any memory access may lead SEGFAULT\.

:::