# Circular reference examples

**Version:** 1.0.0

## Servers

- **URL:** https://httpbin.org/

## Default

### 

```http
PUT /nestedTest
```

#### Request Body

**Content Type:** `application/json`

**Properties:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| foo | string | No | - |
| arr | array[] | No | - |
| obj | object | No | - |


**obj Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff | object | No | - |


**ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| fooa | object | No | - |


**fooa Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| foob: | object | No | - |


**foob: Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| fooc | string | No | - |


### 

```http
PUT /circular
```

#### Parameters

| Name | Location | Type | Required | Description |
| ---- | -------- | ---- | -------- | ----------- |
| Authorization | header | string | Yes | API key. |

#### Request Body

**Content Type:** `multipart/form-data`

**Properties:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| file | object | No | A single file which will be added/updated or a ZIP archive containing files that will be added/updated. The name of the ZIP archive does not matter but the names of the files contained within do. |
| typename | string | No | - |


**file Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| name | string | No | - |
| value | string | No | - |
| formDataContentDisposition | object | No | - |
| simple | boolean | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**contentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |


**headers Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**mediaType Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| subtype | string | No | - |
| parameters | object | No | - |
| wildcardType | boolean | No | - |
| wildcardSubtype | boolean | No | - |


**parent Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| bodyParts | object[] | No | - |
| parameterizedHeaders | object | No | - |


**bodyParts Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| contentDisposition | object | No | - |
| entity | object | No | - |
| headers | object | No | - |
| mediaType | object | No | - |
| messageBodyWorkers | object | No | - |
| parent | object | No | - |
| providers | object | No | - |
| parameterizedHeaders | object | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


**formDataContentDisposition Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| type | string | No | - |
| parameters | object | No | - |
| fileName | string | No | - |
| creationDate | string | No | - |
| modificationDate | string | No | - |
| readDate | string | No | - |
| size | integer | No | - |
| name | string | No | - |


**parameterizedHeaders Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| empty | boolean | No | - |


### This is a schema that is technically circular, but not in a way that will cause infinite recursion when processing it.

```http
POST /not-quite-circular
```

#### Request Body

**Content Type:** `application/json`

**Required:** Yes

**Properties:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| rules | object | No | - |


**rules Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| transitions | object[] | No | - |


**transitions Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| offsetBefore | object | No | - |
| offsetAfter | object | No | - |
| dateTimeAfter | string | No | - |
| dateTimeBefore | string | No | - |


**offsetBefore Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |


**rules Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| transitions | object[] | No | - |


**transitions Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| offsetBefore | object | No | - |
| offsetAfter | object | No | - |
| dateTimeAfter | string | No | - |
| dateTimeBefore | string | No | - |


**offsetBefore Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |


**rules Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| transitions | object[] | No | - |


**transitions Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| offsetBefore | object | No | - |
| offsetAfter | object | No | - |
| dateTimeAfter | string | No | - |
| dateTimeBefore | string | No | - |


**offsetBefore Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |


**offsetAfter Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |


**offsetAfter Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |


**rules Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| transitions | object[] | No | - |


**transitions Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| offsetBefore | object | No | - |
| offsetAfter | object | No | - |
| dateTimeAfter | string | No | - |
| dateTimeBefore | string | No | - |


**offsetBefore Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |


**offsetAfter Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |


**offsetAfter Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |


**rules Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| transitions | object[] | No | - |


**transitions Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| offsetBefore | object | No | - |
| offsetAfter | object | No | - |
| dateTimeAfter | string | No | - |
| dateTimeBefore | string | No | - |


**offsetBefore Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |


**rules Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| transitions | object[] | No | - |


**transitions Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| offsetBefore | object | No | - |
| offsetAfter | object | No | - |
| dateTimeAfter | string | No | - |
| dateTimeBefore | string | No | - |


**offsetBefore Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |


**offsetAfter Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |


**offsetAfter Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |


**rules Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| transitions | object[] | No | - |


**transitions Array item structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| offsetBefore | object | No | - |
| offsetAfter | object | No | - |
| dateTimeAfter | string | No | - |
| dateTimeBefore | string | No | - |


**offsetBefore Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |


**offsetAfter Object structure:**

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| id | string | No | - |
| rules | object | No | - |
