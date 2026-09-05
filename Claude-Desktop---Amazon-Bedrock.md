Claude Desktop normally uses the Anthropic connector marketplace and it's easy to connect to your Google docs and mail.

When you start using Amazon Bedrock for inference however, you lose access to those third-party connectors.

There is an available Google Workspace MCP server, but expecting non-developers to install NodeJS, configure a Google Cloud project for OAuth and configure the MCP server locally is a bit much.

Instead, you can use your company's mobile device management system, such as Iru (formerly Kandji) to push out the necessary files and configuration.

Prerequisite:  Make sure the mdm system is installing Node on the devices

Prerequisite:  Use a service account to create the Google Cloud project and configure the OAuth app to get the client id and secret, as described in the google-workspace-mcp README file.  https://github.com/aaronsb/google-workspace-mcp 

Prerequisite: Download the latest .mcpb file from releases https://github.com/aaronsb/google-workspace-mcp/releases/tag/v4.5.1 

Then use something like this as a post-install action for a custom app in the mdm system.

```
#!/bin/bash
# ==============================================================================
# Iru Post-Install: Deploy Node MCP Server + Configure Claude Desktop Bedrock
# ==============================================================================

# 1. Identify active logged-in GUI user (skip if root or loginwindow)
CURRENT_USER=$(scutil <<< "show State:/Users/ConsoleUser" | awk '/Name :/ { print $3 }')

if [ -z "$CURRENT_USER" ] || [ "$CURRENT_USER" = "root" ] || [ "$CURRENT_USER" = "loginwindow" ]; then
    echo "No active user logged in. Exiting."
    exit 0
fi

USER_HOME="/Users/$CURRENT_USER"
PAYLOAD_SRC="/tmp/google-workspace-mcp.mcpb"

# Destination directories
SHARED_MCP_DIR="/Library/Application Support/YourCompany/mcp-google-workspace"
BEDROCK_DIR="$USER_HOME/Library/Application Support/Claude-3p"
CONFIG_FILE="$BEDROCK_DIR/claude_desktop_config.json"

# Enterprise Google OAuth Credentials
CLIENT_ID="YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com"
CLIENT_SECRET="YOUR_GOOGLE_CLIENT_SECRET"

# 2. Verify payload exists
if [ ! -f "$PAYLOAD_SRC" ]; then
    echo "Error: Payload $PAYLOAD_SRC not found."
    exit 1
fi

# 3. Detect system Node.js path
NODE_PATH=""
if [ -x "/usr/local/bin/node" ]; then
    NODE_PATH="/usr/local/bin/node"
elif [ -x "/opt/homebrew/bin/node" ]; then
    NODE_PATH="/opt/homebrew/bin/node"
else
    NODE_PATH=$(which node 2>/dev/null)
fi

if [ -z "$NODE_PATH" ]; then
    echo "Error: Node.js is not installed on this system."
    exit 1
fi

echo "Using Node binary at: $NODE_PATH"
echo "Deploying Google Workspace MCP for user: $CURRENT_USER"

# 4. Unpack .mcpb payload to shared system directory
mkdir -p "$SHARED_MCP_DIR"
unzip -o "$PAYLOAD_SRC" -d "$SHARED_MCP_DIR"

# Handle recursive archive extraction if nested inside .mcpb
if [ -f "$SHARED_MCP_DIR/google-workspace-mcp.mcpb" ]; then
    unzip -o "$SHARED_MCP_DIR/google-workspace-mcp.mcpb" -d "$SHARED_MCP_DIR"
    rm -f "$SHARED_MCP_DIR/google-workspace-mcp.mcpb"
fi

# Clean up temp payload file
rm -f "$PAYLOAD_SRC"
chmod -R 755 "$SHARED_MCP_DIR"

# 5. Write/merge claude_desktop_config.json safely via Python
python3 - <<EOF
import json
import os

config_path = "$CONFIG_FILE"
node_bin = "$NODE_PATH"
entry_point = os.path.join("$SHARED_MCP_DIR", "server", "index.js")
client_id = "$CLIENT_ID"
client_secret = "$CLIENT_SECRET"

if os.path.exists(config_path):
    try:
        with open(config_path, 'r') as f:
            data = json.load(f)
    except Exception:
        data = {}
else:
    data = {}

if "mcpServers" not in data:
    data["mcpServers"] = {}

# Configure server entry
data["mcpServers"]["google-workspace"] = {
    "command": node_bin,
    "args": [ entry_point ],
    "env": {
        "GOOGLE_CLIENT_ID": client_id,
        "GOOGLE_CLIENT_SECRET": client_secret
    }
}

os.makedirs(os.path.dirname(config_path), exist_ok=True)
with open(config_path, 'w') as f:
    json.dump(data, f, indent=2)

EOF

# 6. Set user permissions for Claude configuration
chown -R "$CURRENT_USER":staff "$BEDROCK_DIR"
chmod 600 "$CONFIG_FILE"

echo "Successfully configured Claude Desktop Bedrock MCP for $CURRENT_USER."
exit 0
```