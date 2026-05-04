# Flowtools Skills

> AI skills for Flow Tool plugin development.

## Installation

Install skills using the `skills` CLI:

```bash
# Install all skills from this repository
npx skills add git@github.com:FlowToolsOrg/flowtools-skills.git
```

## Available Skills

### flowtools-add-cli

Transform existing Flow Tool plugins into CLI-callable plugins.

**Use when**: You have a plugin with UI (`setup()`) and want to add CLI invocation for AI agent integration.

### flowtools-description-to-plugin

Convert natural language descriptions into Flow Tool plugin implementations.

**Use when**: You have feature requirements in natural language and need to create a plugin.

## Quick Start

### 1. Install Skills

```bash
npx skills add git@github.com:FlowToolsOrg/flowtools-skills.git
```

### 2. Use Skills in Your Project

Skills are automatically available to AI agents in your development environment. The agent will load the appropriate skill based on your task.

### 3. Example Usage

**Adding CLI to an existing plugin**:
```
@add-cli Please add CLI compatibility to my plugin at plugins/plugin-greeter
```

**Creating a plugin from description**:
```
@descriptions-to-plugin Create a password generator plugin with options for length and character types
```

## Skill Structure

Each skill follows this structure:

```text
skills/
  skill-name/
    SKILL.md        # Skill instructions and workflows
    templates/      # Optional templates
    examples/       # Optional examples
```

## Development

To contribute or modify skills:

```bash
# Clone the repository
git clone git@github.com:FlowToolsOrg/flowtools-skills.git
# Or use https
git clone https://github.com/FlowToolsOrg/flowtools-skills.git

# Skills are ready to use
```

## License

[MIT License](./LICENSE)

## Author

[HM Suiji](https://github.com/HM-Suiji)
