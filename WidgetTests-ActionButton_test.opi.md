### Execute Jython or Javascript
The script API changed, so scripts need to be updated (unrelated to button).

### Open Display in View to left, right, ..
With BOY, the left, right, .. positioning was only functional in an undisturbed Runtime perspective, and even then control over the actual location was very limited.

Display Builder handles these actions by opening in a new 'Tab'.

### Multiple Actions on a Button
When there are multiple actions assigned to an Action Button, Display Builder always presents a drop-down for selecting one action.
Currently no option to execute all actions on one click.

==> Could add an 'execute_all' option (aka 'hook_all')