# Conventional Commit Builder configuration guide

This guide explains how Conventional Commit Builder selects its configuration and where each displayed list comes from. For the complete feature and usage overview, see the repository [README](../README.md).

## Choose one configuration source

Conventional Commit Builder does not merge project configuration with Visual Studio Code settings. For every run, it uses one source:

1. A supported project configuration in the root of the first Git repository reported by Visual Studio Code.
2. If no project configuration is found or parsed, the effective `conventionalCommitBuilder.*` Visual Studio Code settings.
3. Runtime defaults where the extension implements them.

If a project configuration is active, all `conventionalCommitBuilder.*` settings are ignored for that run, including lists defined under `scopes`, `customTypes`, and `commonCommits`. Keep the full configuration in one place rather than splitting it between a project file and `settings.json`.

## Source comparison

|Behavior|Visual Studio Code settings|Project configuration|
|-|-|-|
|Key names|Prefixed, for example `conventionalCommitBuilder.scopes`|Unprefixed, for example `scopes`|
|Default values|Provided by the extension manifest|Not merged from VS Code; only some runtime fallbacks apply|
|Validation|Basic types/defaults are handled by VS Code|No complete runtime schema validation|
|`New Scope` persistence|Saved to workspace-level `conventionalCommitBuilder.scopes`|Still written to VS Code settings, so it is hidden by the active project configuration on later runs|
|List merging|No merging with project configuration|No merging with VS Code settings or other project files|
|Recommended use|Personal or workspace configuration|Configuration committed and shared with a single project|

### Visual Studio Code example

```json
{
  "conventionalCommitBuilder.scopes": ["api", "ui"],
  "conventionalCommitBuilder.customTypes": [
    {
      "label": "ci",
      "description": "Continuous Integration",
      "detail": "Changes to CI configuration and scripts"
    }
  ],
  "conventionalCommitBuilder.commonCommits": []
}
```

Visual Studio Code calculates the effective value using its regular default, user, workspace, and workspace-folder precedence before the extension reads it.

### Project configuration example

The recommended documented project file is `.commitbuilderrc.json`:

```json
{
  "scopes": ["api", "ui"],
  "referenceRegex": "(?!.*\\/)([^\\d]*)(\\d+)",
  "template": "<type><scope>: <emoji> <reference> - <description>\\n\\n<body>\\n\\n<footer>",
  "newLine": "\\n",
  "emojiFilter": "code",
  "showCommit": false,
  "autoCommit": true,
  "disableEmoji": false,
  "disableReference": false,
  "disableBody": false,
  "disableFooter": false,
  "customTypes": [],
  "commonCommits": []
}
```

Project properties must not use the `conventionalCommitBuilder.` prefix.

In the current version, always include `commonCommits`, using an empty array when no saved messages are required. A project configuration that omits this property can stop the commit flow because the extension reads its `length` without applying a fallback.

## Recognized project configuration locations

The extension initializes `cosmiconfig` with the module name `commitbuilder`. It checks these entries in order in the selected repository root:

1. A `commitbuilder` property in `package.json`.
2. `.commitbuilderrc`.
3. `.commitbuilderrc.json`, `.commitbuilderrc.yaml`, `.commitbuilderrc.yml`, `.commitbuilderrc.js`, `.commitbuilderrc.ts`, `.commitbuilderrc.mjs`, and `.commitbuilderrc.cjs`.
4. `commitbuilderrc`, `commitbuilderrc.json`, `commitbuilderrc.yaml`, `commitbuilderrc.yml`, `commitbuilderrc.js`, `commitbuilderrc.ts`, `commitbuilderrc.mjs`, and `commitbuilderrc.cjs` inside `.config/`.
5. `commitbuilder.config.js`, `commitbuilder.config.ts`, `commitbuilder.config.mjs`, and `commitbuilder.config.cjs`.

Only the first matching file or property is used. Multiple project files are not merged. With the loader options used by the current extension, parent directories are not searched.

For `package.json`, use the same unprefixed structure:

```json
{
  "name": "example-project",
  "commitbuilder": {
    "scopes": ["api", "ui"],
    "customTypes": [],
    "commonCommits": []
  }
}
```

### Repository selection limitations

- The first repository returned by the built-in Visual Studio Code Git extension is always used. The active file or selected SCM repository does not change this selection.
- Project configuration is checked at that repository root only.
- On Windows, project configuration discovery may fail because the current implementation passes the URI path rather than the native filesystem path to the loader. Use Visual Studio Code settings as a workaround.

## List origins

|List|Origin|Can it be replaced?|
|-|-|-|
|Commit types|Eight hard-coded entries plus `customTypes` from the active configuration|Built-ins cannot be removed through configuration; custom entries are appended.|
|Scopes|`scopes` from the active configuration|Yes, by changing that one source. There is no merge or inference.|
|Emoji|The `gitmojis.json` bundled with the extension|No. `emojiFilter` changes filtering/display only.|
|Common commits|`commonCommits` from the active configuration|Yes, by changing that one source.|
|Reference suggestion|A regex match against the selected repository's current branch|Not a list; customize it with `referenceRegex`.|

The extension does not derive types or scopes from:

- Git commit history;
- changed or staged files;
- package or workspace names;
- commitlint or conventional-changelog files;
- other Visual Studio Code extensions.

## Commit types

The built-in type labels are:

```text
feat, fix, style, chore, docs, test, refactor, build
```

`customTypes` appends items to this list. Every entry must contain string values for `label`, `description`, and `detail`; invalid entries are ignored. Duplicate labels are not removed.

```json
{
  "customTypes": [
    {
      "label": "perf",
      "description": "Performance",
      "detail": "A change that improves performance"
    }
  ],
  "commonCommits": []
}
```

## Scopes

`scopes` is an array of strings read from the active source only:

```json
{
  "scopes": ["api", "database", "docs", "ui"],
  "commonCommits": []
}
```

If Visual Studio Code settings contain `["shared"]` and the active project configuration contains `["api"]`, only `api` is displayed.

The Scope picker also contains:

- **None**, which omits the scope;
- **New Scope**, which writes to workspace-level Visual Studio Code settings;
- **One Time Scope**, which is used once and not saved.

When project configuration is active, add permanent scopes directly to that project configuration. **New Scope** does not edit it.

## Common commits

`commonCommits` enables an initial picker containing **New Commit** and all saved commit objects. A saved object's `description` is used as its picker label.

```json
{
  "commonCommits": [
    {
      "type": "chore",
      "scope": "dependencies",
      "emoji": ":arrow_up:",
      "reference": "",
      "description": "update dependencies",
      "body": "",
      "footer": ""
    }
  ]
}
```

Use strings for all seven fields. Empty strings omit optional content.

Saved common commits currently bypass parts of the regular prompt flow. In particular:

- `disableEmoji`, `disableBody`, and `disableFooter` do not remove corresponding saved values;
- the reference prompt can appear even when `disableReference` is enabled;
- the saved `reference` can overwrite a reference entered in that prompt.

## Properties

Prefix each name below with `conventionalCommitBuilder.` only when writing Visual Studio Code settings.

|Property|Type|VS Code default|Meaning|
|-|-|-|-|
|`scopes`|`string[]`|`[]`|Saved scope options.|
|`referenceRegex`|`string`|`(?!.*\/)([^\\d]*)(\\d+)`|Regex used to match a reference in the branch name.|
|`template`|`string`|`<type><scope>: <emoji> <reference> - <description>\n\n<body>\n\n<footer>`|Message structure and regular prompt order.|
|`newLine`|`string`|`\\n`|Case-insensitive regex pattern replaced by line breaks in Description, Body, and Footer.|
|`emojiFilter`|`code` or `description`|`code`|Primary Gitmoji filtering/display field.|
|`showCommit`|`boolean`|`false`|Populates the SCM input but does not disable automatic commit.|
|`autoCommit`|`boolean`|`true`|Creates the commit after the prompts. Set to `false` for manual review.|
|`disableEmoji`|`boolean`|`false`|Skips Emoji in the regular flow.|
|`disableReference`|`boolean`|`false`|Skips Reference in the regular flow.|
|`disableBody`|`boolean`|`false`|Skips Body in the regular flow.|
|`disableFooter`|`boolean`|`false`|Skips Footer in the regular flow.|
|`customTypes`|object array|`[]`|Entries appended to the built-in type list.|
|`commonCommits`|commit object array|`[]`|Reusable complete commit values.|

For a review-before-commit workflow, set:

```json
{
  "conventionalCommitBuilder.autoCommit": false
}
```

When `autoCommit` is `false`, the extension populates the Source Control input regardless of `showCommit`. When both `autoCommit` and `showCommit` are `true`, it populates the input but still commits immediately.

## Template placeholders

The extension recognizes these placeholders:

- `<type>`
- `<scope>`
- `<emoji>`
- `<reference>`
- `<description>`
- `<body>`
- `<footer>`

Their order in `template` determines the normal prompt order. A placeholder absent from the template does not produce its regular prompt. The chosen scope is automatically enclosed in parentheses, and the selected Gitmoji is inserted as its code, for example `:bug:`.

`Uppercase()` and `Lowercase()` can wrap placeholders to transform their final values, for example:

```text
<type><scope>: Lowercase(<description>)
```
