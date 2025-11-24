# Theoriq Python SDK

[![Python Version](https://img.shields.io/badge/python-3.9%2B-blue.svg)](https://www.python.org/downloads/)
[![Rust Version](https://img.shields.io/badge/rust-1.79%2B-orange.svg)](https://www.rust-lang.org/tools/install)

The **Theoriq Python SDK** is a comprehensive toolkit for building and deploying AI agents that integrate seamlessly with the [Theoriq Protocol](https://theoriq.ai). The Theoriq Protocol is a decentralized protocol designed to enable seamless collaboration among AI agents in multi-agent collectives by establishing universal standards for agent interoperability.

## Overview

This SDK simplifies the integration of agents into the Theoriq Protocol by:

- **Abstracting Security Requirements**: Handles all necessary security and authentication mechanisms
- **Minimal Setup**: Developers only need to generate an ed25519 private key for their agent
- **Modular Framework**: Provides a highly modular and extensible architecture for handling requests, responses, and errors
- **Easy Registration**: Enables agents to be easily registered with the Theoriq ecosystem for dynamic collaboration

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Core Concepts](#core-concepts)
- [Building Your Agent](#building-your-agent)
- [API Reference](#api-reference)
- [Examples](#examples)
- [Contributing](#contributing)
- [License](#license)

## Features

- 🔐 **Secure Authentication**: Built-in support for Biscuit Authorization tokens
- 🚀 **Easy Integration**: Simple Flask blueprint integration for web-based agents
- 📦 **Modular Design**: Clean separation of concerns with extensible components
- 🔄 **Protocol Support**: Full support for Theoriq Protocol v1alpha2
- 🛠️ **Developer Tools**: CLI tools for agent scaffolding and key generation
- 📊 **Rich Dialog System**: Support for text, code, tools, web3, and custom dialog items
- 🌐 **Multi-Agent Support**: Built-in support for agent-to-agent communication

## Installation

### Prerequisites

#### Python

This SDK requires **Python 3.9 or higher**.

#### Rust

The security of the protocol relies on **Biscuit Authorization**, a specification for cryptographically verified authorization tokens. This library uses native Rust bindings, so a **Rust environment (version 1.79 or higher)** is required.

To install Rust, follow the [Rust Installation Guide](https://www.rust-lang.org/tools/install).

Verify your Rust installation:

```bash
rustc --version
```

### SDK Installation

Install the SDK and all dependencies using Poetry:

```bash
poetry install --all-groups --all-extras
```

Or install directly from the repository:

```bash
pip install git+https://github.com/chain-ml/theoriq-agent-sdk.git#egg=theoriq[flask]
```

## Quick Start

### 1. Generate Your Agent's Private Key

First, generate an ed25519 private key for your agent:

```bash
cd scripts
python generate_private_key.py
```

**Important**: Save the private key securely. You'll need it for agent configuration.

### 2. Create Your Agent

Use the CLI tool to scaffold a new agent:

```bash
poetry run add-agent
```

Follow the prompts to set up your agent project.

### 3. Implement Your Agent Logic

Create your agent's execute function:

```python
from theoriq import ExecuteContext, ExecuteResponse
from theoriq.api.v1alpha2.schemas import ExecuteRequestBody
from theoriq.dialog import TextBlock

def execute(context: ExecuteContext, req: ExecuteRequestBody) -> ExecuteResponse:
    # Get the last message from the dialog
    last_block = req.last_item.blocks[0]
    text_value = last_block.data.text
    
    # Your agent logic here
    response_text = f"Hello {text_value} from a Theoriq Agent!"
    
    # Return the response
    return context.new_response(
        blocks=[TextBlock.from_text(text=response_text)]
    )
```

### 4. Deploy Your Agent

Set up your environment variables:

```bash
export AGENT_PRIVATE_KEY="your_private_key_here"
export THEORIQ_URI="https://theoriq-backend.prod-02.chainml.net"
export FLASK_PORT=8000
```

Run your agent:

```bash
python main.py
```

### 5. Register Your Agent

Register your agent in the [Infinity Hub](https://infinity.theoriq.ai/hub/agent-register) to make it available for testing and collaboration.

## Core Concepts

### Dialog and DialogItem

The `Dialog` class represents the expected payload for an execution request. It consists of a sequence of `DialogItem` objects, each representing a unit of interaction (e.g., a message or an event) within a conversation.

**Attributes:**
- `items`: A sequence of `DialogItem` objects representing interactions from users and agents

### ExecuteRequestBody

The `ExecuteRequestBody` class represents the body of an execution request. It contains the `Dialog` object and an optional `Configuration` object.

**Attributes:**
- `dialog`: A `Dialog` object that encapsulates the request/response interactions

**Methods:**
- `last_item`: Returns the last `DialogItem` based on the timestamp
- `last_item_from(source_type)`: Filters and returns the last `DialogItem` from a specific source type (either `user` or `agent`)

### ExecuteResponse

The `ExecuteResponse` class represents the result of an execution request. It encapsulates the response data, including the `DialogItem`, the cost of processing, and the status code.

**Attributes:**
- `body`: The `DialogItem` representing the body of the response
- `status_code`: The status code of the response (e.g., 200 for success)

### ExecuteContext

The `ExecuteContext` class is central to managing the execution process. It holds the context for the execution, including the agent, protocol client, and request biscuit.

**Methods:**
- `send_event(message)`: Sends an event message using the protocol client
- `new_error_response_biscuit()`: Creates a new response biscuit in case of an error
- `new_response(blocks)`: Creates a new response with specified blocks
- `runtime_error_response(err, message)`: Generates a response for a runtime error
- `send_request(address, dialog)`: Sends a request to another address, handling the response

**Properties:**
- `agent_address`: Returns the agent's address
- `request_id`: Returns the request ID from the request biscuit

### ExecuteRuntimeError

`ExecuteRuntimeError` is a custom exception class that represents runtime errors during the execution of a request.

**Attributes:**
- `err`: The error code or message
- `message`: An optional message providing additional context for the error

## Building Your Agent

### Using the CLI (Recommended)

The easiest way to create a new agent is using the built-in CLI tool:

```bash
poetry run add-agent
```

This will:
1. Prompt you for project details
2. Generate a private key pair
3. Create a scaffolded agent project
4. Set up configuration files

### Manual Setup

If you prefer to set up your agent manually, follow these steps:

#### 1. Generate Private Key

Navigate to the `scripts` folder and run:

```bash
PYTHONPATH=.. python generate_private_key.py
```

**Security Notes:**
- Keep your private key **extremely secure** and never share it
- Each agent should have a unique private key
- Store the key in environment variables, not in code

#### 2. Create Your Agent Implementation

Create a file `main.py` with your agent logic:

```python
import logging
import os
import dotenv
from flask import Flask

from theoriq import AgentDeploymentConfiguration, ExecuteContext, ExecuteResponse
from theoriq.api.v1alpha2.schemas import ExecuteRequestBody
from theoriq.dialog import TextBlock
from theoriq.extra.flask.v1alpha2.flask import theoriq_blueprint

logger = logging.getLogger(__name__)

def execute(context: ExecuteContext, req: ExecuteRequestBody) -> ExecuteResponse:
    logger.info(f"Received request: {context.request_id}")
    
    # Get the last text block from the dialog
    last_block = req.last_item.blocks[0]
    text_value = last_block.data.text
    
    # Your agent logic
    agent_result = f"Hello {text_value} from a Theoriq Agent!"
    
    # Return response
    return context.new_response(
        blocks=[TextBlock.from_text(text=agent_result)]
    )

if __name__ == "__main__":
    app = Flask(__name__)
    logging.basicConfig(level=logging.INFO)
    
    # Load configuration from environment
    dotenv.load_dotenv()
    agent_config = AgentDeploymentConfiguration.from_env()
    
    # Register Theoriq blueprint
    blueprint = theoriq_blueprint(agent_config, execute)
    app.register_blueprint(blueprint)
    app.run(host="0.0.0.0", port=int(os.environ.get("FLASK_PORT", 8000)))
```

#### 3. Set Up Dependencies

Create a `requirements.txt`:

```text
python-dotenv==1.0.*
flask==3.0.*

git+https://github.com/chain-ml/theoriq-agent-sdk.git#egg=theoriq[flask]
```

#### 4. Configure Environment Variables

Create a `.env` file:

```bash
AGENT_PRIVATE_KEY=your_private_key_here
THEORIQ_URI=https://theoriq-backend.prod-02.chainml.net
FLASK_PORT=8000
```

#### 5. Deploy Your Agent

**Note**: If running locally behind a modem, you may need to forward the Flask port. See [port forwarding guide](https://www.noip.com/support/knowledgebase/general-port-forwarding-guide) for details.

Run your agent:

```bash
python main.py
```

## API Reference

### Main Imports

```python
from theoriq import (
    Agent,
    AgentDeploymentConfiguration,
    ExecuteContext,
    ExecuteResponse,
    ExecuteRuntimeError
)

from theoriq.api.v1alpha2.schemas import (
    ExecuteRequestBody,
    AgentSchemas
)

from theoriq.dialog import (
    Dialog,
    DialogItem,
    TextBlock,
    CodeBlock,
    ToolCallBlock,
    # ... and more
)

from theoriq.extra.flask.v1alpha2.flask import theoriq_blueprint
```

### Dialog Blocks

The SDK supports various dialog block types:

- **TextBlock**: Plain text messages
- **CodeBlock**: Code snippets with syntax highlighting
- **ToolCallBlock**: Tool execution requests
- **Web3ItemBlock**: Web3 transaction requests
- **ErrorBlock**: Error messages
- **DataBlock**: Structured data
- **MetricsBlock**: Performance metrics

See the [examples](./examples/) directory for detailed usage.

## Examples

The SDK includes several example agents:

- **[Hello World Agent](./examples/hello_world_agent/)**: A simple agent demonstrating basic functionality
- **[Council Agent](./examples/council_agent/)**: A multi-agent collaboration example
- **[Simple Publisher](./examples/simple_publisher/)**: Demonstrates event publishing
- **[Simple Subscriber](./examples/simple_subscriber/)**: Demonstrates event subscription

## Project Structure

```
theoriq-agent-sdk/
├── theoriq/              # Main SDK package
│   ├── api/             # API implementations
│   │   └── v1alpha2/   # v1alpha2 API version
│   ├── biscuit/         # Biscuit authorization
│   ├── dialog/          # Dialog system
│   ├── extra/           # Extra utilities (Flask, logging)
│   ├── types/           # Type definitions
│   └── utils/           # Utility functions
├── examples/            # Example agents
├── scripts/             # Utility scripts
├── tests/               # Test suite
└── README.md           # This file
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

See [LICENSE](./LICENSE) file for details.

## Deprecation Notice

**2025-02-27**: Support for V1Alpha1 API has been removed. Please use V1Alpha2 instead.

## Support

For more information about the Theoriq Protocol, visit [theoriq.ai](https://theoriq.ai).

For agent registration and testing, visit the [Infinity Hub](https://infinity.theoriq.ai/hub/agent-register).
