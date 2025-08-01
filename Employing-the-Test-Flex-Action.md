
Developing tasks directly in Autotool’s web interface can be cumbersome:
it only shows the first error encountered, leaving further problems hidden.
It also lacks the usual amenities of a dedicated editor, such as syntax highlighting or live warnings.

This repo contains a test script ([check it out here](https://github.com/fmidue/flex-tasks/blob/main/flex-tasks/tasks/README.md)) to locally test and lint Flex-Tasks configurations
to make the development process a bit nicer,
though it still requires a good bit of setup to get running.

## Test Flex Action Overview

The Test Flex action runs the test script (and sets up the environment for it) automatically in Continuous Integration.
You can simply call the action as a workflow step.
Whether or not you use the local script,
it’s recommended to always run the Test Flex action
to keep your task configurations as neat and clean as possible.

The action will leave a comment containing report files on the triggering commit if issues are detected using

  - **HLint:** style hints
  - **Customized GHCi session:** tests the task against expected interfaces
  - **Custom script:** scans the `Check` module for optimization opportunities


## Example Workflow

You can use this example workflow to call Test Flex:

```yaml
name: Test Flex


on:
  repository_dispatch:
    types: [CI-Completed]

permissions:
  contents: write

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: fmidue/flex-tasks/.github/actions/test-flex@main
        with:
          tasks: TASK_LOCATION
          config: PKGDB_CONFIG_LOCATION
          settings-gens: SETTINGS_GENS_LOCATION
```

Some things of note here:

  - The prior `actions/checkout` step is mandatory.
    This is not included in the action itself to enable preprocessing steps, if necessary.

  - The ALL‑CAPS placeholders (e.g. `TASK_LOCATION`) must be replaced with actual file paths.

  - The workflow is normally triggered by a `repository_dispatch` event (usually from the Haskell CI).
    This prevents it from running if the repository fails to compile.
    This event has to be fired by another workflow.
    See the next section for a copy-pastable example.

  - For detailed explanations of the parameters shown here (and optional ones),
    please see the [README](https://github.com/fmidue/flex-tasks/blob/main/.github/actions/test-flex/README.md) of the action.


## Triggering a Dispatch Event

The action expects to be triggered by a dispatch event.
You can use this snippet to fire a compatible event in any workflow.
Simply add it at the end of the steps list.

```yaml
  - name: Escape commit message
    id: escape
    env:
      COMMIT_MSG: ${{ github.event.head_commit.message }}
    run: |
      echo "commit_msg=$(echo "$COMMIT_MSG" | jq -Rs '.|rtrimstr("\n")')" >> "$GITHUB_OUTPUT"

  - name: Trigger Test-Flex
    uses: peter-evans/repository-dispatch@v3
    with:
      event-type: CI-Completed
      client-payload: '{"sha": "${{ github.sha }}", "message": ${{ steps.escape.outputs.commit_msg }}}'
```


[← Previous: Configuring a Task in Autotool](Configuring-a-Task-in-Autotool) | [Next: How Flex Tasks Work →](How-Flex-Tasks-Work)
