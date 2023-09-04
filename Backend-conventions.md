## Section Definition Files

The section definition files are written in YAML. The structure is not decided yet.

### YAML format

```yaml
- number: 15
  content:
    - text: Three drunken army officers...
    - if:
        hasTitle: "Protector of Sokara"
      then:
        - turnTo: 542
      else:
        - text: If not, read on.
        - choice:
          - text: Step out of the way
            then:
              - turnTo: 44
          - text: Return the insult
            then:
              - turnTo: 266
```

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