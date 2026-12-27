# impl-showplan

English | [简体中文](README.zh-CN.md)

Implements the final plan you approved in [show-plan](https://github.com/Kieran351/show-plan), including your review changes. The agent stops to ask before deviating from the plan, then checks the actual diff against the plan and the repository's coding standards, and reports the results. Manually invoked.

## Install

Follow the prompts to choose your coding agent and installation scope (current project or global):

```sh
npx skills add Kieran351/impl-showplan
```

## Update

Follow the prompts to choose the installation scope to update:

```sh
npx skills update impl-showplan
```

## Uninstall

Remove the global installation:

```sh
npx skills remove impl-showplan -g
```

For a project installation, run the command in that project directory without `-g`.
