## Section Definition Files

The YAML is written in resources.

![image](https://github.com/keykey7/fabbwled/assets/48135649/0f603cb0-cb76-42b1-b3a5-279eb2f1005b)


### YAML format

### Summary

The following actions are implemented:

`text`, `turnTo`, `acquireKeyword`, `checkTickBox`, `acquirePossession`, `if`, `choice`, `useResurrectionDeal`, `spendShards`

The following conditions are implemented:

`hasTitle`, `hasKeyword`, `needsAtLeastShards`, `isTickBoxDone`, `hasPosession`, `isResurrectionPossible`

Note: all of this can be expanded in the future if you need something.

#### File

A YAML file is a list of sections with the following properties:

| name    | description                       | type     |
|---------|-----------------------------------|----------|
| number  | the number of the section         | number   |
| content | all of the actions in the section | Action[] |

#### Action
An action can be one of many actions

##### Text Action

A text action has a single property, `text`. It contains the text as a string. Note: [use multiline strings](https://yaml-multiline.info/).

```yaml
- text: Three drunken army officers...
```

##### TurnTo Action

The `turnTo` action is a _terminating action_, no other actions should be after it in a branch. It takes a number and goes to that section.

```yaml
- turnTo: 456
```

##### AcquireKeyword Action
The `acquireKeyword` action is a action which defines which item is acquired in a section. It takes a string and adds this keyword to the player.

```yaml
- acquireKeyword: Acid
```

##### CheckTickBox Action
The `checkTickBox` action is a action which increments the check count of the current section tickbox. It takes a boolean and then adds one to the checkBox on the player.

```yaml
- checkTickBox: true
```

##### AcquirePossession Action
The `acquirePossession` action is a action which adds the provided string possession to the player.

```yaml
- acquirePossession: sword
```
##### UseResurrectionDeal Action
The `useResurrectionDeal` action is a action which uses the resurrection deal stored in the player.

```yaml
- useResurrectionDeal: true
```

##### SpendShards Action
Use `spendShards` to spend shards. Negative numbers are allowed and will acquire shards.

```yaml
- spendShards: 100
- spendShards: -50
```

##### If Action

The `if` action takes a `Condition` after the `if`. It also has the `then` property, which takes a list of actions. Optionally, it has the `else` property which in turn contains a list of actions that are executed if the condition is false.

```yaml
- if:
    hasKeyword: test
  then:
    - text: has test keyword
  else:
    - text: does not have test keyword
```

```yaml
- if:
    hasKeyword: bonus
  then:
    - text: you get a bonus!
```

##### Choice Action

The `choice` action gives the user a simple choice.
Below the choice, we have a list of choices. Each choice has a `text` with the text of the choice and a `then`, which is the list of actions executed if the choice is selected.

```yaml
- choice:
    - text: Step out of the way
      then:
        - turnTo: 44
    - text: Return the insult
      then:
        - turnTo: 266
```

##### spendShards Action

the `spendShards` action is for spending shards. Make sure you have enough shards by doing this in a `if` with `needsAtLeastShards`
```yaml
- spendShards 10
```

#### Conditionals

Some actions like `if` take a conditional. For now, are the following conditionals. There are the following conditionals.

`hasTitle: STRING`, `hasKeyword: STRING`, `needsAtLeastShards: NUMBER,`, `isTickBoxDone: BOOLEAN`, `hasPossession: STRING`, `needsAtLeastShards: NUMBER`, `isResurrectionPossible: BOOLEAN`. These cannot be combined.

Example:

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

There's a [schema](https://github.com/keykey7/fabbwled/blob/main/fabbwled-backend/section-schema.json) for it.

You can set up the schema in IntelliJ to get autocomplete for the properties.

1) Open your YAML file
2) In the bottom right, click on "No JSON schema"
![image](https://github.com/keykey7/fabbwled/assets/48135649/9de1eec1-adf8-499b-a2d1-2e010c84dd3d)
3) Click on "New Schema Mapping" 
![image](https://github.com/keykey7/fabbwled/assets/48135649/0e37b770-792c-407b-8496-9904245d495d)
4) Edit the "New Schema" to have the name "Section" and the URL `https://github.com/keykey7/fabbwled/blob/main/fabbwled-backend/section-schema.json`.
5) Selection "JSON Schema version 7" 
![image](https://github.com/keykey7/fabbwled/assets/48135649/b5c1920b-acbc-4402-8efb-b96ba1350b9c)
6) Click OK
7) Now, you can always select "Section" as the JSON Schema in the dialog after step 2.