# Simple Publisher Example

A basic example demonstrating how to publish messages to a notification channel using the Theoriq SDK.

## Overview

This example shows how to:
- Create a publisher agent
- Periodically publish messages to a notification channel
- Use the publisher context to send events

## Setup

1. Install dependencies:
   ```bash
   poetry install --all-groups --all-extras
   ```

2. Set up environment variables:
   ```bash
   export AGENT_PRIVATE_KEY=your_private_key_here
   export THEORIQ_URI=https://theoriq-backend.prod-02.chainml.net
   ```

3. Run the publisher:
   ```bash
   poetry run python main.py
   ```

## How It Works

The publisher agent periodically sends messages to its notification channel, demonstrating the publish/subscribe pattern in the Theoriq Protocol.

## Related Examples

- See `simple_subscriber` for a corresponding subscriber example
- Check the main [README](../../README.md) for more information
