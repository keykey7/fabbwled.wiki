## Section Definition Files

The section definition files are written in YAML. The structure is not decided yet.

## Package name for sections

Each person creates their own package called `s{FIRST SECTION}_{LAST SECTION}`. Then there are `Section{SECTION}.java` classes inside. All numbers are padded with zeroes to three digits.

```
book
 |- book1
       |- s001_036
                |- Section001.java
                |- Section002.java
       |- s037_072
                |- Section037.java
                |- Section038.java
```