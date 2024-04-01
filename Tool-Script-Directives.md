Tool script directives are special attributes read by PyTower when it parses a tool script. They help make tool scripts more presentable, user-friendly, and register metadata. All of them are optional, but recommended for accessibility.

List of directives:
- `TOOL_NAME`: Registers the name used by PyTower (by default it uses the script's file name)
- `VERSION`: Script version
- `AUTHOR`: Script author
- `URL`: External URL for more information (e.g., a link to a forum post)
- `INFO`: Further info printed when calling `pytower info <toolname>`
- `PARAMETERS`: Dictionary of required parameters and their types (registered as `ToolParameterInfo` instances)
- `IGNORE=True`: Tells PyTower to skip over this script. Useful for shared libraries or utility scripts

By default PARAMETERS will be loaded as an empty dictionary. For examples involving the directives, [see the built-in `tools` scripts](https://github.com/rainbowphysics/PyTower/tree/main/tools)