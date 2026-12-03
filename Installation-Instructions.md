## Overview

The Datadog plugin for Grok Build connects the Grok Build agent to your Datadog organization through a preconfigured Datadog MCP server. Once it's installed, you can query logs, metrics, traces, dashboards, and more in the Grok Build chat.

This guide explains how to install and configure the plugin, check that it works, and fix common problems. Installation takes three steps:

1. Install the plugin
2. Configure the plugin
3. Sign in to Datadog

## Prerequisites

- A Datadog account with the [required permissions](https://docs.datadoghq.com/mcp_server/setup/?tab=antigravity#required-permissions)
- Grok Build installed

## Installation

### Step 1 - Install the plugin

In the Grok Build sidebar, click **Customize**.

<img width="1156" height="334" alt="The Customize item in the Grok Build sidebar" src="https://github.com/user-attachments/assets/3a2bec8d-cc88-4f21-97b2-ed7e87e74d4b" />

In the marketplace, search for `Datadog` then click **Add** to add it.

<img width="769" height="210" alt="Searching for Datadog in the marketplace and clicking Add to add the plugin" src="https://github.com/user-attachments/assets/c72117a4-a900-46fb-86e8-ceefc46c7064" />

At first, the plugin shows an MCP error. This is expected: the Datadog MCP server cannot start because the site is not yet configured. Proceed to [Step 2](#step-2---configure-the-plugin).

<img width="774" height="533" alt="After adding the plugin, the MCP section shows an error because the Datadog site is not set up yet" src="https://github.com/user-attachments/assets/e7ba0f74-8fc8-46d0-be78-c32f8f4875f8" />

### Step 2 - Configure the plugin

Click **Configure**, select a Datadog Domain, then click **Save**.

<img width="486" height="560" alt="The Configure dialog with a Datadog Domain selector and a Save button" src="https://github.com/user-attachments/assets/802e88b6-e02d-480f-ba31-08d54a95ffd0" />

If you're not sure which site you use, check the URL in your browser when you're logged in to Datadog:

| If your Datadog URL starts with | Enter | MCP domain              |
| ------------------------------- | ----- | ----------------------- |
| `https://app.datadoghq.com`     | `us1` | `mcp.datadoghq.com`     |
| `https://us3.datadoghq.com`     | `us3` | `mcp.us3.datadoghq.com` |
| `https://us5.datadoghq.com`     | `us5` | `mcp.us5.datadoghq.com` |
| `https://app.datadoghq.eu`      | `eu`  | `mcp.datadoghq.eu`      |
| `https://ap1.datadoghq.com`     | `ap1` | `mcp.ap1.datadoghq.com` |
| `https://ap2.datadoghq.com`     | `ap2` | `mcp.ap2.datadoghq.com` |
| `https://uk1.datadoghq.com`     | `uk1` | `mcp.uk1.datadoghq.com` |

For more information, see [Getting Started with Datadog Sites](https://docs.datadoghq.com/getting_started/site/).

### Step 3 - Sign in to Datadog

Now the MCP section shows a **Sign in** button:

<img width="744" height="238" alt="After configuring the site, the MCP section shows a Sign in button" src="https://github.com/user-attachments/assets/c3a3d40f-b627-4f0d-a521-8d6bf031c806" />

Click **Sign in** and complete the authorization flow in your browser. Now the Datadog MCP Server shows as connected:

<img width="762" height="535" alt="The Datadog MCP server shows as connected" src="https://github.com/user-attachments/assets/f6547902-d79f-49e5-9009-9d134361ddaa" />

## Verify the installation

To confirm the plugin is working, open a new conversation in the Grok Build chat and ask a question about your Datadog data, for example:

- `What monitors are currently alerting?`
- `Show me error logs from the last hour`

The agent should call the Datadog MCP server and return results from your Datadog organization. If it reports an authentication or connection error instead, check that the plugin's MCP section shows the Datadog MCP server as connected.
