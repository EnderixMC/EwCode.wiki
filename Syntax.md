# Syntax
## Basic Usage
`<command>:<arg(s)>`

Replace `<command>` with the command you're calling and replace `<arg(s)>` with the argument(s) for the command. If you have more than one argument, separate them with a comma.

*Example:* `print:"Hello ","World!"`
## Creating Functions
```
func <func-name>:
<code>
^
```
Replace `<func-name>` with the name of your function, and `<code>` with your code.

*Example:*
```
func SayHiTwice:
print:"Hi!"
print:"Hi again!"
^
```
## Calling Functions
`call:<func-name>`

Replace `<func-name>` with the name of your function as a string

*Example:* `call:"SayHiTwice"`