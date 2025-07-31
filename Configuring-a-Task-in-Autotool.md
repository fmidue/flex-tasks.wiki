
While working on a task configuration you'll want to test it in Autotool at some point.
Most Flex‑Tasks functionality can be tested on its own (more on that later). However, certain aspects, such as the overall style of the output,
can only be fully inspected in Autotool.
You may also want to confirm that your configuration actually works in Autotool, not just locally.


## Accessing Autotool

There are two main ways you can access Autotool:

  1. We run an instance permanently [here](https://autotool.fmi.uni-due.de/).
  1. You can pull our [Autotool repo](https://git.uni-due.de/fmi/autotool-dev) and build it yourself (instructions in the README), then locally work with your copy.

The Autotool repo is private, so you will need to get access from us first.


## Testing Flex-Tasks on a Local Build

Follow these steps on a local build to test a task:

  1. Make sure you are running **dev mode** (this should be the default anyway).
  1. Hover **Task** in the navigation at the top of the screen.
  1. Select **Choose Server**.
  1. Confirm the default server and select **Flex → Flex-Flex** in the task tree.
  1. Choose any template and continue.
  1. Paste your task and confirm.
  1. An instance will be created for you to interact with.

If your task produces any errors, you will be able to see them in the terminal running the Autotool backend.
You can also run the same steps described for the live instance (next section) on a local build.
This works the same way but also lets you see detailed error messages.


## Testing Flex-Tasks on the Live Instance

>**Disclaimer:**
> A major downside of this method is that you won’t be able to inspect error messages.
> If something goes wrong, you’ll just see a generic server error.
> As such, testing new tasks on the live server is not recommended.

If you still want to do this, here are the steps:

  1. Navigate into some lecture (or create a new one first).
  1. Hover **Lecture** in the navigation at the top of the screen.
  1. Select **Create task** in the popup menu.
  1. Select **Flex → Flex-Flex** in the task tree.
  1. Choose any template and continue.
  1. Paste your task and confirm.
  1. An instance will be created for you to interact with.
  >**⚠️ Important: Do not actually finalize creation of the task.**

This method only works if you have at least a `tutor` access level on the server (otherwise you will not be authorized to create new tasks).


[← Previous: Getting Started](Getting-Started) | [Next: Employing the Test Flex Action →](Employing-the-Test-Flex-Action)
