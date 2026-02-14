# Publishing to VS Code Marketplace

If you decide to publish this theme to the VS Code Marketplace, here's how to do it.

## Prerequisites

1. **Create a Publisher Account**
   - Go to [Visual Studio Marketplace Publisher Management](https://marketplace.visualstudio.com/manage)
   - Sign in with your Microsoft/Azure account
   - Create a publisher (choose a unique publisher ID)

2. **Install vsce (VS Code Extension Manager)**
   ```bash
   npm install -g @vscode/vsce
   ```

3. **Get a Personal Access Token (PAT)**
   - Go to [Azure DevOps](https://dev.azure.com)
   - Click on your profile → Security → Personal Access Tokens
   - Create a new token with:
     - Organization: All accessible organizations
     - Expiration: Custom defined (1 year recommended)
     - Scopes: Marketplace (Manage)

## Update package.json

Before publishing, update the `publisher` field in `package.json`:

```json
{
  "publisher": "your-publisher-id",
  ...
}
```

## Publishing Steps

### 1. Login to Marketplace

```bash
vsce login <your-publisher-id>
```

Enter your Personal Access Token when prompted.

### 2. Package the Extension (Optional - for testing)

```bash
vsce package
```

This creates a `.vsix` file you can install locally to test before publishing.

### 3. Publish

```bash
vsce publish
```

Or increment the version and publish in one command:

```bash
# Patch version (0.0.1 -> 0.0.2)
vsce publish patch

# Minor version (0.0.1 -> 0.1.0)
vsce publish minor

# Major version (0.0.1 -> 1.0.0)
vsce publish major
```

## Updating Your Published Extension

1. Make your changes
2. Update `CHANGELOG.md` with your changes
3. Run `vsce publish <patch|minor|major>` to publish the update

## Unpublishing

If you need to remove the extension from the marketplace:

```bash
vsce unpublish <publisher-id>.yamanote-theme
```

## Resources

- [VS Code Extension Publishing Documentation](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)
- [vsce CLI Reference](https://github.com/microsoft/vscode-vsce)
