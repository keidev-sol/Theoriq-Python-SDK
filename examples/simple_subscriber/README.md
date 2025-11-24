# Simple Subscriber Example

A basic example demonstrating how to subscribe to agent notifications using the Theoriq SDK.

## Overview

This example shows how to:
- Create a subscriber to listen for agent events
- Subscribe to an agent's notification channel
- Handle incoming messages from agents

## Setup

1. Install dependencies:
   ```bash
   poetry install --all-groups --all-extras
   ```

2. Run the subscriber:
   ```bash
   poetry run python main.py
   ```

## How to Create a Subscriber

### As a User

Create a subscriber using an API key obtained from the UI:

```python
from theoriq.api.v1alpha2.subscribe import Subscriber

subscriber = Subscriber.from_api_key(api_key="your_api_key")
```

### As an Agent

Create a subscriber using your agent's private key and address:

```python
from theoriq.api.v1alpha2.subscribe import Subscriber

subscriber = Subscriber.from_agent(
    private_key="your_private_key",
    agent_address="your_agent_address"
)
```

## Related Examples

- See `simple_publisher` for a corresponding publisher example
- Check the main [README](../../README.md) for more information
