# Madia for Gemini CLI

Connect Gemini CLI to your [Madia](https://usemadia.app) workspace to find decisions, review project progress and capture notes. You need a Madia account and must be 18 or older.

## Connect

1. Install the extension from this repository.

   ```sh
   gemini extensions install https://github.com/TreetopNetworks/madia-gemini-extension
   ```

2. Review the extension details and confirm installation. Start a new Gemini CLI session and run `/mcp list`.
3. Run `/mcp auth madia` if sign-in is required. In your browser, sign in to Madia, check the workspace and account, and authorize the connection.
4. Try a read-only request. “Use Madia to list the projects I can see. Don’t change anything.”

## What the connection can do

The extension connects directly to [Madia’s hosted MCP server](https://api.usemadia.app/mcp) over HTTPS. The manifest contains no access keys, local commands or hooks.

Madia acts within your workspace permissions. Its tools can read records, save notes, send messages and change work. Aria can perform additional actions, including changes to membership and sending email when configured. Review requested actions before allowing them. Only connect workspaces whose content you have permission to share with Gemini. Keep children’s personal information out of requests and shared records.

## Remove the extension

```sh
gemini extensions uninstall madia
```

To revoke access, also disconnect the linked agent in Madia.

[Setup](https://usemadia.app/connectors) · [Privacy](https://usemadia.app/privacy) · [Terms](https://usemadia.app/terms) · [Support](mailto:support@usemadia.app)
