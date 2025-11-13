---
title: ComfyUI Web Interface
emoji: 🚀
colorFrom: blue
colorTo: green
sdk: gradio
sdk_version: 4.31.0
app_file: webui.py
pinned: false
---

# ComfyUI Web Interface

This is a user-friendly web interface for ComfyUI, designed to be easily deployed as a Hugging Face Space or run locally.

## Features

- **Intuitive UI**: A Gradio-based interface that simplifies the ComfyUI workflow.
- **Style Presets**: Save and load positive/negative prompt prefixes.
- **Workflow Management**: Edit, save, and switch between different workflow templates.
- **OpenAI-compatible API**: Exposes an API endpoint compatible with OpenAI's Chat Completions format for image generation.
- **Scheduler**: Keep remote servers alive with scheduled generation tasks.
- **History**: View and manage previously generated images.

## How to Use

1.  **Generator Tab**: Configure your generation settings, including model, sampler, dimensions, and prompts.
2.  **Settings Tab**: Manage workflow templates and user preferences.
3.  **OpenAI API Tab**: Start a local server that mimics the OpenAI API for programmatic image generation.
4.  **History Tab**: Browse, preview, and delete your generated images.

## Configuration

- The application saves all user data (configs, workflows, outputs) to the `data/` directory.
- You can configure the data directory by setting the `WEBUI_DATA_DIR` environment variable.
- You can configure the autosave interval in the Settings tab.
