A Checklist Template (Template for short) is something the user would prepare a head of time.

It is isolated from everything else so that it can be modified at any time.

## Properties

| Property Name | Default Value | Description |
| :------------ | :------------ | :---------- |
| Name          | `''`          | Name of the Template. User editable. Could be an empty string. Max length: 256.
| Steps         | `[]`          | A list of steps in the Template. Not directly editable. Updated by adding/removing steps through UI.
| Creation Date | `$now()`      | When the Template was created. Not editable.
| Modified Date | `$now()`      | When the Template was last modified. Not directly editable. Updated by modifying other properties.
| Accessed Date | `$now()`      | When the Template was last used to spawn an instance. Not directly editable. Updated by spawning new instances.

## Notes

- To make it easier to use, a template doesn't need a name. However, to avoid confusion, some placeholder is needed when the name is empty. The name string should also be trimmed on both ends.