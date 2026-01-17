# LiveKit Agent Setup Guide

## Overview

This guide walks you through creating a real-time voice/video agent using LiveKit. The agent integrates various plugins for AI memory, web searching, and more.

## Prerequisites

- Python environment
- Virtual environment tool (e.g., venv)
- Package manager (e.g., uv)

## Installation

### Step 1: Create and Activate a Virtual Environment

Create a virtual environment and activate it:

```bash
python -m venv venv
venv\Scripts\activate  # On Windows
```

### Step 2: Create requirements.txt

Create a `requirements.txt` file with the following dependencies:

- `livekit-agent` → Create a real-time voice/video agent
- `livekit-plugins-openai` → Connect OpenAI models with LiveKit
- `livekit-plugins-google` → Connect Gemini models with LiveKit
- `livekit-plugins-silero` → Text-to-Speech (voice output)
- `livekit-plugins-noise-cancellation` → Remove background noise
- `mem0ai` → AI Memory
- `duckduckgo-search` → Real-time web searching without tracking
- `langchain-community` → Ready-made LLM tools & integrations
- `requests` → Call APIs via HTTP
- `python-dotenv` → Load API keys from .env file

Install the dependencies:

```bash
uv add -r requirements.txt
```

## Setup

### Step 3: Create a .env File

Create a `.env` file to store your API keys and configuration variables.

### Step 4: Create agent.py

Implement your agent logic in `agent.py`.

### Step 5: Download Model Files

To use the turn-detector, Silero, and noise-cancellation plugins, download the required model files:

```bash
python agent.py download-files
```

## Usage

### Step 6: Run in Console Mode

Start your agent in console mode to run inside your terminal:

```bash
python .\agent.py console
```

### Step 7: Connect to Playground

Start your agent in dev mode to connect it to LiveKit and make it available from anywhere on the internet:

```bash
python .\agent.py dev
```