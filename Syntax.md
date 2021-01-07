VenusScript has a simple syntax. Lines of code are written on a new line without semicolons, which makes writing code easier.

Example:
`print("Hello World!")`

## Variable types

| Type          | Description                 |
| ------------- | ----------------------------|
| any           | Combines all types          |
| array         | Array value                 |
| bool          | Boolean value               |
| decimal       | Double value                |
| ref           | Function reference          |
| int           | Number value                |
| string        | String value                |
| void          | Nobody (only for functions) |
| map           | Table (Map) value           |

## Variable declaration
`name = value`

## Functions
Function having string and int parameters with string return type:
```
def ArgsTest(string a, int b): string{
    return a+b
}
```
