# Marshal

https://docs.ruby-lang.org/ja/2.6.0/doc/marshal_format.html

## Integers (easy)
### 0
```
0408 6900
```
The typecode 69 is ASCII i. The typecode is followed by the value of the integer. Zero is represented as 00.

### 1
```
0408 6906
```
Here we see that the encoded value for one is 06, not 01 as we might expect at first. This allows for more efficient storage of smaller numbers. -123 <= x <= 122 can be encoded in just one byte.

## Larger integers
What happens once we go beyond integer values that can be represented in one byte? Marshal simply writes the number of bytes needed to represent the value, followed by the value, least significant byte first. Leading zeroes are not encoded.

### 123
```
0408 6901 7b
```
01 indicates that the value takes up one byte, followed by the value itself.

### 256
```
0408 6902 0001
```
256 requires two bytes.

### 2**30 - 1
```
0408 6904 ffff ff3f
```
This is the largest value you can serialize as an integer. Above this, Marshal starts serializing integers as a “bignum”.

## Negative integers
### -1
```
0408 69fa
```
fa is -6 in two’s complement, which mirrors how 1 is encoded as 6.

### -124
```
0408 69ff 84
```
Here the first byte is -1 in two’s complement. This indicates that one byte of value follows. The value has had leading FF bytes removed, similar to large positive integers.

### -257
```
0408 69fe fffe
```
-257 requires two bytes.

### -(2**30)
```
0408 69fc 0000 00c0
```
This is the largest negative value you can serialize as an integer before becoming a bignum.

http://jakegoulding.com/blog/2013/01/15/a-little-dip-into-rubys-marshal-format/
