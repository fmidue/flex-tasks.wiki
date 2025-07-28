# Overview

Flex-Tasks provide a faster, more flexible method for creating exercises in our e-learning platform Autotool,
removing the need to touch the core codebase for every new idea.


## Goal

Normally, tasks have to be added to Autotool's code directly, implementing some task interface in the process.
Flex-Tasks instead let you define tasks through a configuration file,
which is interpreted at runtime to create an exercise.


## Why

Flex-Tasks speed up development and make Autotool more accessible to educators and student assistants. By removing the need to modify Autotool’s internals, they lower the barrier for experimenting with new exercise formats.


## Use Cases

It's not immediately obvious when you would want to use Flex-Tasks instead of a _traditional_ Autotool task.
Here are some scenarios where they could be more convenient:


| When | Advantage |
| ---- | --------- |
| Prototyping completely new tasks | See changes right away instead of recompiling Autotool each time. |
| Adding variations of existing tasks | Reuse functionality without writing the usual Autotool boilerplate. |
| Being unfamiliar with or not having access to Autotool’s codebase | Design exercises via Flex-Tasks’ simplified interface. |


<div style="display: flex; justify-content: space-between;">
  <a href="Home">Home ⏎</a>
  <a href="TaskStructure">Next: Basic Task Structure →</a>
</div>
