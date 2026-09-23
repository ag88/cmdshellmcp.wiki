Welcome to the cmdshellmcp wiki!

## missing `writeFile` , `applyPatch` tools

Check in `cmdshellmcp.json` if
```
"disableTools": ["writeFile", "applyPatch"],
```
is defined in there.

This is defined in the stock `cmdshellmcp.json`, remove that so that "writeFile", "applyPatch" would be available as normal MCP functions published in the MCP server.
