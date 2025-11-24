# Hello World Agent Example

A simple example agent demonstrating basic functionality of the Theoriq Python SDK.

## Overview

This example shows how to:
- Set up a basic agent with Flask
- Handle incoming requests
- Return text responses
- Use various dialog block types (text, web3, errors)

## Setup

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Set up environment variables in `.env`:
   ```bash
   AGENT_PRIVATE_KEY=your_private_key_here
   THEORIQ_URI=https://theoriq-backend.prod-02.chainml.net
   FLASK_PORT=8000
   ```

3. Run the agent:
   ```bash
   python main.py
   ```

## Usage

Once running, your agent will be available at `http://localhost:8000`. You can interact with it through the Theoriq Protocol.

## Code Structure

- `main.py`: Main agent implementation with Flask server
- `requirements.txt`: Python dependencies
- `scripts/`: Helper scripts for installation and running

## Next Steps

- Register your agent in the [Infinity Hub](https://infinity.theoriq.ai/hub/agent-register)
- Explore other examples in the `examples/` directory
- Read the main [README](../../README.md) for more details
