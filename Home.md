# Features

## Convert Old-Style `Small[Mc|Metacello]Project` to `SmallProject`

- Usage: `mySmallMcOrMetacelloProject becomeSmallProject`
- Motivation: We are phasing out the SmallProject subclasses because MC, Metacello, etc are simply loading/packaging strategies employed by a particular project, which can be changed during its lifetime. `#becomeSmallProject` captures the conversion and provides a button on a project's Magritte form.