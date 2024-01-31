- All contracts must implement the `contractapi.ContractInterface`. 
    - The easiest way to do this is to embed the `contractapi.Contract` struct within your own contract
- All public functions of a contract struct will be exposed to chaincode. 
## function parameters 
- First parameter as type `contractapi.TransactionContextInterface` is the context. It can be ignored
- For the rest only following parameter types are accepted: 
  ```
      string
      bool
      int (including int8, int16, int32 and int64)
      uint (including uint8, uint16, uint32 and uint64)
      float (float32, float64)
      time.Time
      Arrays/slices of any allowable type
      Struct (whose public fields are all of the allowable types or another struct)
      Pointer to struct
      map[string][...] with values of any of the allowable types
      interface{} (dead option in nodejs)
  ```
### Common types that are not accepted
- `[]byte`: use `string` instead
- Any type that is nil (nodejs gateway limit):
  - Solution 1: give empty value(s) to indicate undefined.
  - Solution 2: specify fields by `json:"info,omitempty"`[?]
- `...`: parameter like `...string` or `...int` (nodejs gateway limit)
## function return values
- If the function is defined to return zero values then a success response will be returned for all calls to that contract function
- If the function is defined to return one value then that value may be any of the allowable types listed for parameters or error.
- If the function is defined to return two values then the first may be any of the allowable types listed for parameters and the second must be error
### Allowed return types
- a struct
- one of the basic types
  - `string`
  - `error`
  - `bool`
  - float: `float32`, `float64`
  - `int`: `int16`, `int32`, `int64`, `int8`, `uint`, `uint16`, `uint32`, `uint64`, `uint8`
  - interface
- an array/slice of allowed return types
- `time.Time`: serialized in node client in format of `2024-01-29T01:55:45.000Z`

### Common types that are not accepted
- pointer
