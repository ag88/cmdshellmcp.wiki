Welcome to the cmdshellmcp wiki!


## I cannot connect, I'm getting authorization errors etc

Check in [`cmdshellmcp.json`](https://github.com/ag88/cmdshellmcp/blob/main/cmdshellmcp.json) in your current working directory if
```
  "auth": "_my_secret_auth_token_"
```
is defined in there.

This is defined in the stock `cmdshellmcp.json`. This controls the `Authorization: Bearer auth_token` challenge by the mcp server.
Update the auth token with an appropriate token, and connect from the client with the same auth token.

If your client cannot support `Authorization: Bearer auth_token` authentication, you could remove this parameter in the config
file, but that then any clients can connect to your MCP server instance without authentication.

This is a pretty large security risk given that these tool calls can run `allow_listed` commands or call 
MCP methods such as writeFile, patchFile etc.

## missing `writeFile` , `applyPatch` tools

Check in [`cmdshellmcp.json`](https://github.com/ag88/cmdshellmcp/blob/main/cmdshellmcp.json) in your current working directory if
```
"disableTools": ["writeFile", "applyPatch"],
```
is defined in there.

This is defined in the stock `cmdshellmcp.json`, remove that parameter so that "writeFile", "applyPatch" would be available as normal MCP functions published in the MCP server.
