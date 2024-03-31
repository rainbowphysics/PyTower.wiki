## `pytower run` arguments
 - -i/--input: Input file to use (default: CondoData)
 - -o/--output: Output file to use (default: CondoData_output)
 - -s/--select: Selection mode to use (default: `items`)
 - -v/--invert: Flag to invert selection
 - -j/--json: Flag to skip Suitebro parser steps
 - -@/--parameters: Beginning of *tool parameters*

### Tool parameter format:
 - Parameters are separated by spaces and have the format `param=value`
 - For example, `pytower run MyTool -@ offset=0,0,300 foo=42` passes two parameters to MyTool: `offset` with the value `xyz(0,0,300)` and `foo` with the value `42`.

### Selection modes:
- `items` (default): Everything except property-only objects (CondoSettingsManager_2, Ultra_Dynamic_Sky_##, CondoWeather_2729, etc.)`
- `name:<NAME>`: Selects object by name (both custom name and internal object name)
- `customname:<NAME>`: Select objects by custom name (name assigned in game)
- `objname:<NAME>`: Select objects by internal object name only
- `group:<ID>`: Select objects by group id
- `regex:<PATTERN>`: Select objects by regular expression pattern (matches both custom name and object name)
- `all`: Everything including property-only objects
- `none`: Nothing (can be useful for generation tools)