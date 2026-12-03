# Connect n8n to Ryze AI

Use [Ryze AI](https://www.get-ryze.ai/) directly for one-off tasks. For automated workflows in n8n, connect the platforms you need in Ryze, select your workspace, and set up a Ryze API key. Live tools require an active Ryze plan or trial.

## Configure the workflow

Import the [inactive starter workflow](../configs/n8n_workflow.json) and add your Gemini and Ryze credentials. To build the workflow from scratch, follow these steps.

1. Add a Chat Trigger and an AI Agent in a test workflow.
2. Attach a chat model with your own credentials to the AI Agent's chat-model port.
3. Attach an **MCP Client Tool** node to the AI Agent's tool port. Set the transport to **Streamable HTTP**, endpoint to `https://connector.get-ryze.ai/mcp` and authentication to **Bearer Auth**. Store the key as an n8n credential. See [Ryze API key setup](https://help.get-ryze.ai/agent-api) and the [n8n MCP Client Tool reference](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolmcp/).
4. Select read-only tools for a report workflow if your node supports tool filtering. Test with one known account, for example: “For the specified account and last seven completed days, report spend and conversions without making changes.”
5. Review the result before enabling schedules, writes or external delivery. Keep account changes behind permissions and approval.

To run a report from local files, attach matching CSV exports to your assistant and run the report once outside n8n.
