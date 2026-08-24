<img src="assets/CCB.png" alt="Conventional Commit Builder" width="80%">

# Conventional Commit Builder

Conventional Commit Builder is a Visual Studio Code extension that guides you through composing a commit message. It supports configurable commit types, scopes, Gitmoji, issue references, reusable commit messages, and custom commit templates.

## Features

- Provides input boxes and selection lists for writing commit messages.
- Prompts you to select files to stage when the selected Git repository has no staged changes.
- Detects an issue or ticket reference from the current branch name.
- Supports templates based on the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) structure.
- Provides a bundled [Gitmoji](https://github.com/carloscuesta/gitmoji) list.
- Supports configuration in Visual Studio Code settings or a project configuration file.

## Usage

Start Conventional Commit Builder in one of these ways:

1. Click the Conventional Commit Builder icon in the Source Control view.
2. Open the Command Palette (`Ctrl + Shift + P` or `Cmd + Shift + P`) and select **Conventional Commit Builder: Commit staged files.**

The prompts are normally displayed in the order in which their placeholders occur in `template`. With the default template, the flow is:

1. **Changes to Stage**: shown only when the selected repository has no staged changes.
2. **Common Commit**: shown only when `commonCommits` is not empty. Choose a saved message or **New Commit** to continue through the regular prompts.
3. **Type**: choose one of the eight built-in types or an entry from `customTypes`.
4. **Scope**:
   - **None** omits the scope.
   - A saved scope selects a value from `scopes`.
   - **New Scope** enters a scope and writes it to the Visual Studio Code workspace setting.
   - **One Time Scope** enters a scope without saving it.
5. **Emoji**: choose an entry from the Gitmoji list bundled with the extension.
6. **Reference**: confirm or replace the reference detected from the current branch.
7. **Description**, **Body**, and **Footer**: enter the remaining message text.

The exact prompts depend on the placeholders in `template` and the `disable*` settings.

## Configuration sources and priority

The extension uses exactly one configuration source for a run. Project configuration and Visual Studio Code settings are **not merged**.

The priority is:

1. The first supported project configuration found in the root of the first Git repository returned by Visual Studio Code.
2. If no project configuration is found or it cannot be parsed, the effective `conventionalCommitBuilder.*` Visual Studio Code configuration.
3. Built-in defaults for settings for which the runtime implements a fallback.

Consequences of this priority:

- If a project configuration is active, values configured under `conventionalCommitBuilder.*` in user, workspace, or workspace-folder settings are ignored, including `scopes`, `customTypes`, and `commonCommits`.
- Project configuration does not inherit missing values from Visual Studio Code settings.
- Do not split configuration between `.commitbuilderrc.json` and `settings.json`. Put every value needed by the project in the project configuration.
- In a multi-repository workspace, the extension always uses the first repository reported by the built-in Git extension. It does not choose a configuration based on the active editor or selected Source Control repository.

### Visual Studio Code settings

Visual Studio Code combines its default, user, workspace, and workspace-folder configuration according to its normal configuration precedence. Extension keys in `settings.json` use the `conventionalCommitBuilder.` prefix:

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

Use this source when you want user-wide or workspace-level configuration managed by Visual Studio Code. **New Scope** is saved to `conventionalCommitBuilder.scopes` at workspace level.

### Project configuration

Project configuration keys do not use the `conventionalCommitBuilder.` prefix. For example, use `scopes`, not `conventionalCommitBuilder.scopes`.

The documented project filename is `.commitbuilderrc.json`. The underlying configuration loader also checks the following locations, in this order, relative to the selected repository root:

1. The `commitbuilder` property in `package.json`.
2. `.commitbuilderrc`.
3. `.commitbuilderrc.json`, `.commitbuilderrc.yaml`, `.commitbuilderrc.yml`, `.commitbuilderrc.js`, `.commitbuilderrc.ts`, `.commitbuilderrc.mjs`, and `.commitbuilderrc.cjs`.
4. The equivalent `commitbuilderrc*` files inside `.config/`.
5. `commitbuilder.config.js`, `commitbuilder.config.ts`, `commitbuilder.config.mjs`, and `commitbuilder.config.cjs`.

Only the first matching configuration is used. The current loader checks the selected repository root only; despite the conventional behavior associated with some configuration loaders, it does not search parent directories in this extension.

Example `.commitbuilderrc.json`:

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
  "customTypes": [
    {
      "label": "ci",
      "description": "Continuous Integration",
      "detail": "Changes to CI configuration and scripts"
    }
  ],
  "commonCommits": []
}
```

> **Important:** In the current version, a project configuration must contain `commonCommits`, even when it is only an empty array. Omitting it can stop the commit flow when the extension tries to read its length. Other omitted properties are not filled from Visual Studio Code settings.

> **Scope persistence:** When project configuration is active, **New Scope** still writes to the Visual Studio Code workspace setting, not to the project file. Because the project file remains the active source, that newly written scope will not appear on the next run. Edit the project configuration manually to make a project scope reusable.

> **Windows limitation:** The current version passes the URI form of the repository path to the configuration loader instead of the native filesystem path. As a result, project configuration discovery may fail on Windows. If it does, use `conventionalCommitBuilder.*` Visual Studio Code settings until this is fixed.

### `package.json` project configuration

When configuring the extension in `package.json`, put the same unprefixed properties under the `commitbuilder` property:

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

This is a project configuration source, so it replaces rather than extends Visual Studio Code settings.

## Where each list comes from

|Prompt or list|Built-in values|Configurable property|How configuration is applied|
|-|-|-|-|
|Commit types|`feat`, `fix`, `style`, `chore`, `docs`, `test`, `refactor`, `build`|`customTypes`|Valid custom entries are appended to the built-in list. They do not replace it.|
|Scopes|None|`scopes`|The list is read only from the active configuration source. It is not inferred from Git history, packages, or changed files.|
|Emoji|Bundled `gitmojis.json` list|`emojiFilter` only changes filtering/display|The emoji list itself cannot be replaced through configuration.|
|Common commits|None|`commonCommits`|The list is read only from the active configuration source.|
|Reference suggestions|Current branch name|`referenceRegex`|The first regex match is offered as the reference. This is not a list.|

The extension does not read commit types or scopes from commit history, commitlint, conventional-changelog configuration, package/workspace names, or settings owned by other extensions.

### Custom commit types

Every `customTypes` entry must contain three string properties. Entries with a missing or non-string `label`, `description`, or `detail` are ignored at runtime.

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

Custom types are appended as provided. Duplicate labels are not removed.

### Scopes

`scopes` must be an array of strings:

```json
{
  "scopes": ["api", "database", "docs", "ui"],
  "commonCommits": []
}
```

There is no list merging. For example, if Visual Studio Code settings contain `["shared"]` and an active project file contains `["api"]`, the prompt contains `api`, not `shared` and not both values.

### Common commits

Each common commit should provide string values for all template fields. Its `description` is also used as the label in the Common Commit picker.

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

Current-version limitations when a saved common commit is selected:

- `disableEmoji`, `disableBody`, and `disableFooter` do not remove values already present in the saved common commit.
- The reference prompt can still be displayed when `disableReference` is `true`.
- A reference entered in that prompt can be overwritten by the saved common commit's `reference` value.

Use an empty string in fields that should not appear, and test common commits that include a reference before relying on them.

## Configuration properties

The property names below are unprefixed in project configuration. Prefix them with `conventionalCommitBuilder.` in Visual Studio Code settings.

|Property|Type|VS Code default|Behavior|
|-|-|-|-|
|`scopes`|`string[]`|`[]`|Saved choices displayed in the Scope prompt.|
|`referenceRegex`|`string`|`(?!.*\/)([^\\d]*)(\\d+)`|Regular expression used to find a reference in the branch name.|
|`template`|`string`|`<type><scope>: <emoji> <reference> - <description>\n\n<body>\n\n<footer>`|Commit message layout and normal prompt order.|
|`newLine`|`string`|`\\n`|Case-insensitive pattern replaced with a newline in Description, Body, and Footer values. The value is passed to `RegExp`, so regex metacharacters are significant.|
|`emojiFilter`|`"code"` or `"description"`|`code`|Chooses whether filtering is based primarily on Gitmoji code or description. It does not change the emoji list.|
|`autoCommit`|`boolean`|`true`|Commits automatically after the prompts.|
|`showCommit`|`boolean`|`false`|Populates the Source Control input box. It does not prevent automatic commit; set `autoCommit` to `false` for review.|
|`disableEmoji`|`boolean`|`false`|Skips the Emoji prompt during the regular new-commit flow.|
|`disableReference`|`boolean`|`false`|Skips the Reference prompt during the regular new-commit flow.|
|`disableBody`|`boolean`|`false`|Skips the Body prompt during the regular new-commit flow.|
|`disableFooter`|`boolean`|`false`|Skips the Footer prompt during the regular new-commit flow.|
|`customTypes`|`{ label, description, detail }[]`|`[]`|Adds valid entries to the eight built-in commit types.|
|`commonCommits`|commit object array|`[]`|Adds reusable complete commit messages and enables the Common Commit prompt.|

### Automatic commit and review behavior

|`autoCommit`|`showCommit`|Result|
|-|-|-|
|`true`|`false`|The commit is created automatically without intentionally populating the SCM input.|
|`true`|`true`|The SCM input is populated, but the commit is still created immediately. This is not a review mode.|
|`false`|Either value|The SCM input is populated and no commit is created automatically.|

## Template placeholders

- `<type>` is replaced with the selected commit type.
- `<scope>` is replaced with the selected scope enclosed in parentheses, or with an empty string.
- `<emoji>` is replaced with the selected Gitmoji code, for example `:bug:`.
- `<reference>` is replaced with the confirmed issue or ticket reference.
- `<description>`, `<body>`, and `<footer>` are replaced with their prompt values.

Only placeholders present in `template` produce regular prompts. Their order in the template determines their normal prompt order.

## Text transformation functions

Text transformation functions can wrap a template placeholder:

|Function|Effect|
|-|-|
|`Uppercase()`|Converts the selected or entered value to uppercase.|
|`Lowercase()`|Converts the selected or entered value to lowercase.|

For example:

```text
<type><scope>: Lowercase(<description>)
```

## Contributing

If you would like to contribute to Conventional Commit Builder, fork the repository and submit a pull request. Contributions are welcome.

## License

Conventional Commit Builder is licensed under the MIT License.
