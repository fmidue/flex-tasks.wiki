
Let's talk about how Flex-Tasks works under the hood.
It’s not required reading for creating tasks,
you can safely skip it if you just want to use Flex‑Tasks.
But if something behaves unexpectedly,
understanding these mechanisms can help you troubleshoot more effectively.


## How Configurations Are Interpreted

Flex-Tasks uses the [hint](https://github.com/haskell-hint/hint) library to interpret code at runtime.
hint essentially provides an interface to a GHCi session, which is used to evaluate expressions on the fly.

Here’s the basic process:

  1. **Parsing:** The configuration is split into individual module strings.

  1. **Caching:** These modules are written to a cache directory as files if they don't exist yet.

  1. **Loading:** hint then loads the files and queries the mandatory interfaces described on the [Task Structure page](Task-Structure).

  1. **Integration:** The results are used to implement Autotool’s standard task interface.


## File Loading Staged

The files are created (or restored from cache) and loaded in four stages:

  1. **Task creation:** `TaskSettings` is loaded to validate the task’s settings.

  1. **First student access:** `TaskData` generates the task instance.

  1. **Student views instance:** `Description` provides the task description.

  1. **Student submits solution:** `Parse` and `Check` run to evaluate the submission and give feedback.

> 💡 **The `Global`, `TaskSettings` and any optional extra modules are loaded at every stage.**
>
> 💡 **`Check` is defined as a String value inside `TaskData`.**
> **It’s stored in the task instance after `TaskData` runs but isn’t written to disk until step 4.**

## How Submissions Are Stored

Student submissions are stored as a single String internally.
This preserves Autotool’s existing submission model without requiring structural changes.

Here’s what happens behind the scenes:

- Autotool collects POST parameters from the input form created by Flex‑Tasks.

- Flex‑Tasks encodes these parameters into a String, which becomes the stored submission.

Most of the time, Flex‑Tasks handles this automatically.
Only if you create custom input forms will you need to ensure the correct parameter names are provided.

> 💡 **Submissions are parsed from this encoded String.**
> **Flex‑Tasks can also automatically generate a parser for you in the vast majority of cases.**

You can find more information on this topic on these pages:

- Custom Forms (does not exist yet)
- Custom Parsers (does not exist yet)

## How `TaskData` Values Are Stored

The `TaskData` module’s interface generates a `TaskData` value, a data type defined in `Global`.
This value represents an individual student’s task instance and is passed to `Description` and `Check` to produce personalized output.

But there’s a problem: Autotool doesn’t know the type of this value ahead of time.
If we stored it directly in Autotool’s own task instance data type, Autotool would need to be aware of every possible `TaskData` type, which would defeat the flexibility of Flex‑Tasks.

### Current Approach

- The `TaskData` value is converted into a String instead of being stored directly.

- Later, that String is inserted verbatim into calls to `Description` and `Check`.

This method usually works fine, but it can trigger unexpected errors if certain conditions aren’t met.
For details on those edge cases, see the in‑depth discussion on the TaskData page (does not exist yet).


[← Previous: Employing the Test Flex Action](Employing-the-Test-Flex-Action) | [Next: OutputCapable →](OutputCapable)
