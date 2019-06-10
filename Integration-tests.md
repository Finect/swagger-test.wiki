## Write test directly in Swagger and run on Postman

Run tests:
> driven-swagger-test ./swagger.yaml

[Examples in test folder](https://github.com/Finect/swagger-test/blob/master/test/definition-spec.js)

Vendor extension `x-pm-test` in Swagger 2.0 (These can be specified for any response, except `default`.)

```
responses:
  200:
    description: "successful operation"
    schema:
      type: "array"
      items:
        $ref: "#/definitions/Pet"
    x-pm-test:
    - params:
      - name: status
        in: query
        value: '{{status}}'
  400:
    description: "Invalid status value"
    x-pm-test:
      - params:
        - name: status
          in: query
          value: 'aaaaaa'
```

### `x-pm-test` object representation

- x-pm-test (array, optional) - Tests array.
    - description (string, optional) - Description used in postman endpoint name.  
    - params (array, optional) - Define parameters values in test 
        - name (string, required) - Param name. Required to all parameters, except body.
        - in (string, required) - The location of the parameter. Possible values are `query`, `header`, `path`, `formData` or `body`.
        - value (string, required) - Value to fetch in parameter
    - plugins (array, optional) 
        - name (string, required) - Plugin name to use
        - params (object) - Object to define parameters to plugin
    - raw (string, optional) - Define your custom postman test.
        
> For cases where any explicit test are be specified, they are inferred directly from the Swagger operation's specification

**YAML example (apply to any response in swagger definition)**
```
x-pm-test:
- description: Get pets by status
  params:
  - name: status
    in: query
    value: '{{status}}'
  plugins:
    - name: valueCheck
      params:
        item: 'id'
        value: 0
    - name: isArray
      params:
        item: 'tags'
    - name: isObject
      params:
        item: 'category'
```
 
### Test executed for all response 
- Test if content-type in response, correspond to `consumes` definition in swagger
- Test if HTTP status code in response, correspond to `responses` definition in swagger
```
√  Content-Type is present
√  Status code is XXX
```

For example: **DELETE /pet/123**
```
paths:
  /pet/{petId}:
    delete:
      summary: "Remove pet to the store"
      operationId: "deletePet"
      consumes:
      - "application/json"
      produces:
      - "application/json"
      parameters:
      - name: "petId"
        in: "path"
        description: "ID of pet that needs to be removed"
        required: true
        type: "integer"
        format: "int64"
      responses:
        204:
          description: Pet delete
```
- Test if content-type in response, is `application/json`
- Test if HTTP status code in response, is `204` 


### Plugins

- Test if specific response property has specific value.
- Test if specific response property is an object
- Test if specific response property is an array
- Test if body response is empty
- Test if the response matches the schema

```
√  [NAME] is XXX
√  [NAME] is object
√  [NAME] is array
√  Body is empty
√  Schema is valid

```
For example, if do you have the following response (200):
```
  {
    "id": 0,
    "category": {
      "id": 0,
      "name": "string"
    },
    "name": "doggie",
    "photoUrls": [
      "string"
    ],
    "tags": [
      {
        "id": 0,
        "name": "string"
      }
    ],
    "status": "available"
  }
```

- Test if `id` is `0` using plugin `valueCheck`
- test if `category` is an `object` using plugin `isObject` 
- test if `tags` is an `array` using plugin `isArray` 

```
responses:
  200:
    description: "successful operation"
    schema:
      type: "array"
      items:
        $ref: "#/definitions/Pet"
    x-pm-test:
    - params:
      - name: status
        in: query
        value: '{{status}}'
      plugins:
        - name: valueCheck
          params:
            item: 'id'
            value: 0
        - name: isArray
          params:
            item: 'tags'
        - name: isObject
          params:
            item: 'category'
```

### Postman params/headers/body and Variables
You can pass values in request using const or variables. `Params[].name` and `Params[].in` must be correspond to `parameters[].name` and `parameters[].in` in your swagger definition.

#### Const parameters values
```
/pet/{petId}:
  get:
    tags:
    - "pet"
    summary: "Find pet by ID"
    description: "Returns a single pet"
    operationId: "getPetById"
    consumes:
    - "application/json"
    produces:
    - "application/json"
    parameters:
    - name: "petId"
      in: "path"
      description: "ID of pet to return"
      required: true
      type: "integer"
      format: "int64"
    responses:
      200:
        description: "successful operation"
        schema:
          $ref: "#/definitions/Pet"
        x-pm-test:
         - params:
            - name: petId
              in: path
              value: 1
      400:
        description: "Invalid ID supplied"
        x-pm-test:
         - params:
            - name: petId
              in: path
              value: 'aaaaaa'
```
#### In Body 
`params[].name` is optional, because you can define only one parameter in body 😊

```
/pet:
  post:
    tags:
    - "pet"
    summary: "Add a new pet to the store"
    description: ""
    operationId: "addPet"
    consumes:
    - "application/json"
    produces:
    - "application/json"
    parameters:
    - in: "body"
      name: "body"
      description: "Pet object that needs to be added to the store"
      required: true
      schema:
        $ref: "#/definitions/Pet"
    responses:
      201:
        description: New pet created
        x-pm-test:
        - params:
          - in: body
            application/json: {
              "id": 0,
              "category": {
                "id": 0,
                "name": "string"
              },
              "name": "doggie",
              "photoUrls": [
                "string"
              ],
              "tags": [
                {
                  "id": 0,
                  "name": "string"
                }
              ],
              "status": "available"
            }
```
#### Variables 
Variables are symbolic names that represent the information you store in them. The information the variables represent can change, but the operations on the variable remain the same. 

> $ driven-swagger-test

```
Usage: driven-swagger-test <JSON or YAML Swagger file definition> [options]

Create Postman collection with test from swagger

Options:
  -v, --version              output the version number
  -g --global [var]          Add global variables (default: [])
  -r, --run [dataFile]       Run postman collection using newman cli.
  -s, --save                 Save postman collection to disk
  -t, --tokenUrl [tokenUrl]  Override token url in swagger.
  -h, --help                 output usage information
```

You have two options to use global variables. 

1- `--global` option: Array of **name** and **value** object

> $ driven-swagger-test -g [{ name: 'base-url', value: 'http://localhost:10010' }]

```
Global variables. 
──────────────────────────────────────────────────────
base-url: http://localhost:10010
──────────────────────────────────────────────────────
```

2- `--run` option (boolean | string): Run postman collection using external json data file

Example file: **development-data.json**
```
{
    "key": "k3Z00bOs6Cekt79zAyDYSf",
    "tag": 4425,
    "pet": 123
}
```

> $ driven-swagger-test -g [{ name: 'base-url', value: 'http://localhost:10010' }] -r /usr/src/app/test/development-data.json

```
Using external data file: /usr/src/app/test/development-data.json

Global variables. 
──────────────────────────────────────────────────────
      base-url: http://localhost:10010
           key: k3Z00bOs6Cekt79zAyDYSf
           tag: 4425
           pet: 123
──────────────────────────────────────────────────────
```

You can use variables in the following form in the swagger definition - {{variableName}}. The string {{variableName}} will be replaced with its current value when Postman resolves the variable.

```
/pet/{petId}:
  get:
    tags:
    - "pet"
    summary: "Find pet by ID"
    description: "Returns a single pet"
    operationId: "getPetById"
    consumes:
    - "application/json"
    produces:
    - "application/json"
    parameters:
    - name: "petId"
      in: "path"
      description: "ID of pet to return"
      required: true
      type: "integer"
      format: "int64"
    responses:
      200:
        description: "successful operation"
        schema:
          $ref: "#/definitions/Pet"
        x-pm-test:
         - params:
            - name: petId
              in: path
              value: {{pet}}
``` 

All variables are saved as `collection variables`in Postman collection if `--save` option is used.

#### Save and reuse values using Postman collection variables
TODO

### Global test
Many times, it is recommended define an unique response object structure for all response. Imagine that you define the following object in all your responses:
```
{
  "code": 200,
  "data": ...
}
```
Where `code` corresponds to the HTTP status code and `data` corresponds to the request result. Now we want to test code value in each response. Rather than write one test by response, we can define **a global test**
```
x-pm-test:
  tests:
    - raw: |
        var body = JSON.parse(responseBody);
        tests['Internal code response is ok'] = body.code === pm.response.code;
      except:
        responses:
          - 201
          - 401
        methods:
          - delete
```
If we want to exclude any response or method, use **except** in test. **Raw** could be any Postman test.

### Export postman collection: `--save` option
Postman support import single swagger files, but...

Go to **test** folder and import [petstore.swagger.yaml](https://github.com/Finect/swagger-test/blob/master/test/swaggers/petstore-swagger.yaml) in Postman. Now import [generated postman collection](https://github.com/Finect/swagger-test/blob/master/test/swaggers/petstore-swagger-postman.json) and look the different between both collection. 

Do you need another reason? Compare `params`, `headers`, `body`, `test` and `variables` in any endpoint. 

