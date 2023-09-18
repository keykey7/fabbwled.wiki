## Section Definition Files

The YAML is written in resources.

![image](https://github.com/keykey7/fabbwled/assets/48135649/0f603cb0-cb76-42b1-b3a5-279eb2f1005b)


### YAML format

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