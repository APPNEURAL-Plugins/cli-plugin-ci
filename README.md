# @appneural/cli-plugin-ci

## Project Overview

This plugin provides continuous integration (CI) tools for the APPNEURAL platform. It enables users to automate builds, tests, and deployments using intelligent commands and automation.

## Benefits

- Automate build, test, and deployment workflows
- Integrate with other plugins for end-to-end CI/CD
- Improve code quality and release speed
- Scalable for personal and enterprise use

## Installation

```bash
npm add @appneural/cli-plugin-ci
```

## Available Commands (using anx tools)

| Command | Description |
| --- | --- |
| plugin-ci build <project> | Build a project |
| plugin-ci test <project> | Run tests for a project |
| plugin-ci deploy <project> | Deploy a project |
| plugin-ci status <project> | Get CI status for a project |
| plugin-ci logs <project> | View CI logs for a project |
| plugin-ci config <project> <options> | Configure CI settings for a project |

## Example Usage

```sh
# Build a project
an tools plugin-ci build "my-app"

# Run tests
an tools plugin-ci test "my-app"

# Deploy a project
an tools plugin-ci deploy "my-app"

# Get CI status
an tools plugin-ci status "my-app"

# View CI logs
an tools plugin-ci logs "my-app"

# Configure CI settings
an tools plugin-ci config "my-app" --env "production"
```

---
For more details, see the documentation or contact the maintainer.
