A Checklist Template (Template for short) is something the user would prepare a head of time.

It is isolated from everything else so that it can be modified at any time.

## Properties

| Property Name | Default Value | Description |
| :------------ | :------------ | :---------- |
| Name          | `''`          | Name of the Template. <br> User editable. <br> Could be an empty string. <br> Max length: 256.
| Steps         | `[]`          | A list of steps in the Template. <br> Not directly editable. <br> Updated by adding/removing steps through UI.
| Creation Date | `$now()`      | When the Template was created. <br> Not editable.
| Modified Date | `$now()`      | When the Template was last modified. <br> Not directly editable. <br> Updated by modifying other properties.
| Accessed Date | `$now()`      | When the Template was last used to spawn an instance. <br> Not directly editable. <br> Updated by spawning new instances.

## Notes

- To make it easier to use, a template doesn't need a name. However when displayed, to avoid confusion, some placeholder is needed when the name is empty. The name string should also be trimmed on both ends.