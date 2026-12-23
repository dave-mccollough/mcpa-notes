# MCP Foundations

## Hosts, Clients and Servers

- MCP Host
  - AI Application the user interacts with
  - Manages user interaction, its connection to a model, and one or more MCP clients.
- MCP Client
  - Component inside the host that communicates with the MCP server
- MCP Server
  - Exposes tools, capabilitites, data etc
  - Often connects to other systems to provide these capabilities

## Model interaction

- The model can select from tools made available by the host
- Generates responses, but does send MCP messages
- The host:
  - Decides which capabilities the model can see
  - Passes the model's requests to the the right client
  - Returns results to the model
- The client
  - Carries protocol messages
- The Server
  - Does system specific work

- Client and Server communication
  - A host creates one client for each server it uses.
  - Clients and servers exchange messages over a transport.
  - MCP defines two standard transports:
    - `stdio`
      - Allows MCP clients to launch a local server as a subprocess
      - Exchanges messages using standard input and output
    - Streamable HTTP
      - Allows a client to communicate with a server using an HTTP endpoint
      - Server can be local or remote
  - MCP also allows for custom
    ![alt text](image.png)

- MCP does not eliminate connections between hosts and servers, it reduces the # of integration interfaces that must be designed
- Hosts create seperate MCP clients for each server it uses

- MCP standardizes the boundary between AI applications and the capabilities they use. It reduces the need to build a different integration interface for every application-system pairing.

- MCP defines how AI apps and servers exchange context and invoke capabilities

- MCP does not determine which language model an application uses, how the model reasons a request, or how the app manages context

- MCP does not replace APIs or data sources a server exposes
- MCP does not eliminate authenticaion, authorization, testing, operational controls, etc

## Shared Protocol

- Reusability
  - MCP servers expose capabilities once for multiple clients
- Vendor Neutral
  - MCP is an open protocol
  - Not tied to one model provider
- Portability
  - An MCP server can be used by different compatible hosts without requiring changes to its protocol interface.
  - Portability does depend on the host and server being compatible.
- Composability
  - A host can connect to multiple MCP servers and make their capabilities available inside one AI application.
  - The host and the model do the composing work.
  - MCP does not define a cross-server workflow.
  - Connecting several servers grows the tool list the model sees
  - Two servers may expose the same name, such as `search`

## Tradoffs

- Direct integrations may be the best choice when one application needs a small, stable integration that is unlikely to expand.
- MCP makes sense when
  - Several applications or different types of hosts need the same capability
  - An org wants a consistent way to expose and govern capabilities
  - Applications can benefit from combining capabilities from multiple servers.
- MCP is designed for assistants and other MCP-compatible apps. Other apps may require more traditional integration approaches.

- Decision questions
  1. How many applications need the capability?
  2. How frequently does the underlying system change?
  3. Do the consumers use compatible technologies, or would a protocol boundary improve interoperability?
  4. Would other MCP-compatible hosts benefit from the capability?
  5. Is the org prepared/mature enough to operate, secure, and govern the server?
  6. Does MCP provide a meaningful advantage over an existing shared library or internal service?
