# Overview
A typical BearML file is as below.
```
int: 100
# this is a literial value
[li]
literial: |
  Today 
  is 
  a good day.
escaped: A\ngood\nday.

>>> list group
expanded: >
  - >
    - abcdefg
    - hijklmn
  - >
    - opqrstu
folded: >
  [["this", "is", "a", "list"], []]
mixed: >
  - >
    ["1.23", "4.56", "7.89", "0.12", "3.45", "6.78"]
  - >
    ["9.12", "3.45", "6.78", "9.01", "2.34", "5.67"]
```

# Elements
BearML has three elements: Group, Key(Comment, Key alias, key), Content.

## Group
A typical group label is as below:
```
>>> a group
```
- Group label's identifier is '__>>>__'.
- The identifier must be placed at the beginning of the line.
- White spaces at start and end will be ignored.
- Group label's name can contain any characters, but it cannot be empty or blank.
- The name 'default' is reserved and the default group is always at the top of the config file.(Default group does not have group label)
- Group name must be unique.
- Special characters such as '\', '\n' should be escaped.

':' should be escaped too. The follow case will be interpreted as a key.  

```
>>> a group: 
```
<br>

## KeyContentPair

A typical key content pair is as below:
```
# a comment
[ a_key_alias ]
key name: a content
```
- Comment and key alias can be omitted. 
- The order cannot be changed.

<br>

## Key
### Comment
A typical comment is as below:
```
# a comment
```
- Comment's identifier is '__#__'.
- Comments are recognized as keys' comments only by placing them directly above the key or key alias.
- The identifier must be placed at the beginning of the line.  

The line below will not be treated as a comment.
```
  # a broken comment
```
<br>

### Key alias
A typical key alias is as below:
```
[ a_key_alias ]
```
- Key alias's indentifier is '__[]__'.
- The identifier '__[__' must be placed at the beginning of the line.
- Key alias cannot be empty or blank.
- White spaces at start and end will be ignored.
- Key alias will shadow the key with the same name that appears later.
- Key alias name must match the following regex.  
  `@?[a-zA-Z_][a-zA-Z_0-9]*`.

<br>

### key
A typical key is as below:
```
a key: <content>
```
- Key's identifier is '__:__'.
- Key name can contain any characters, but it cannot be empty or blank.
- Key name must be unique in group.
- Key's first character cannot be white space.
- White spaces at end will be ignored.
- Special characters such as '\', '\n' should be escaped.
- ':' and '#' should be escaped too.

<br>

## Content
BearML has four content types: Escaped value, Literial value, Expanded list and Folded list.
<br>

### Escaped value
A typical escaped value is as below:
```
<key>: an escaped value 
```
- Escaped value does not have identifier.
- The escaped value can contain any characters, but it cannot be empty or blank.
- The white spaces at start and end will be ignored.
- The special characters such as '\', '\n' should be escaped.

### Literial value
A typical literial value is as below:
```
<key>: |
  A Literial
       Value
    <- EOF
<- EOF
```
This value will be interpreted as follows.
```
A Literial
    Value
  <- EOF
```
- Literial value's identifier is '__|__' .
- Literial value should have indent(two white spaces) in every line.
- Literial value can contain any characters. Empty or White spaces will be recogonized.

The following case will be interpreted as an escaped value, valued as '|'.  
```
<key>: |
<- EOF
```

### Expanded List
A typical expanded list is as below:
```
<key>: >
  - >
    - 1.3
    - 2.6
  - >
    - 3.7
```
- Expanded list's identifier is '__>__' . Nodes identifier is '__-__'
- Every node can include any kind of content(Escaped value, Literial value, Expanded list and Folded list)
- Every node should have indent(two white spaces).

Blank line can be included in the expanded list but the blank line should also have indent(two white spaces) too.  
The following example is valid.
```
<key>: >
  <- EOF
  - abc
  <- EOF
  - def
```
Empty list is also valid. 
```
<key>: >
  <- EOF
```
Empty list can only represent as `List<T>`(`T` is not `List<>`).  
Empty list object like `List<List<T>>` will be serialized as `List<T>`(`T` is not `List<>`)  
  
The following case will be interpreted as an escaped value, valued as '>'.  
```
<key>: >
<- EOF
```
<br>

### Folded list
A typical folded list is as below:
```
<key>: >
  [["Today\nis", "not"], ["monday."]]
```
- Folded list's identifier is '__>__' . Nodes identifier is '__[]__'.
- Folded list should be in one line(except the list identifier).
- Every item in list should be surrounded by __""__.
- The special characters in every item such as '\n' should be escaped.
- '"'should be escaped too.

Empty list is also valid. 
```
<key>: >
  []
```
Empty list can only represent as `List<T>`(`T` is not `List<>`).  
Empty list object like `List<List<T>>` will be serialized as `List<T>`(`T` is not `List<>`)