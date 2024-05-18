TabScript is an interpreted language written with the purpose of simplifying the logic needed to write interactive fiction.

# Statements
A statement is written between parenthesis.
Multiple commands can be used in a single statement with the '|' operator. If the command on the left returns 'false' or fails for any other reason, execution of the current statement stops and continues to the next statement.

Statements cannot be nested, so anything resembling the following is invalid:
`(say "Hello" | (say "Error"))`

# Code Structure
Indentation is not required and is only recommended to aid readability.

## Sections
In Tabscript, your code is divided into sections with `.section` followed by the name. At minimum, your code must have a start section, written as '.section start'. A section ends when another one begins and execution doesn't flow into the next defined section.

## Blocks
Before writing statements, you must define a block within the section.
Each block needs a scope, either `local` or `global`. Replace the `<scope>` in the examples with `local` or `global`.
`local` is used for a block which only executes within the current section.
`global` is used for a block that executes everywhere after TAB enters the section.
Blocks are ended with `(end)`.

Blocks cannot be nested, so anything resembling the following is invalid:
```
(begin local auto)
    (begin local auto)
    (end)
(end)
```

There are 4 types of blocks.

### auto
Auto blocks execute automatically when TAB enters the current section. If multiple auto blocks are defined, then they will be executed in the order that they were defined. This block is defined as `(begin <scope> auto)`

### action
Action blocks are executed only if the user provides a valid input for the given block. Action blocks are defined as `(begin <scope> action <pattern>)` where pattern is the possible inputs to trigger the action. Action blocks are only processed when there are no more auto blocks to execute and no other blocks are being executed.

Possible input patterns are written between double quotations. Multiple patterns can be used for the same action block. If we wanted to write a block that is executed when the user enters "cast" we would write `(begin <scope> "cast")`. If we want multiple inputs to trigger the same block, we can write `(begin <scope> "option1" "option2")`.

What if we want to let the user write `I cast a fireball`? We can write `(begin <scope> "cast,fireball")` which will check if `cast` and `fireball` are in the input. What if we also want the to let the user write `I conjure a fireball`? We can write `(begin <scope> "cast,fireball" "conjure,fireball")` which will check if `cast` and `fireball` or `conjure` and `fireball` are in the input.

### event
Event blocks are executed only if the given condition evaluates to true. Events are processed every time the user provides input. An event block if defined as `(begin <scope> event <condition>)` where `<condition>` is the condition that enables the event to trigger.

Conditions are covered in the Expressions page of the wiki.

Here's an example event:
```
(begin local event $health < 5)
    (color "red")
    (say "Your health is getting low.")
    (default color)
(end)
```

### dialogue
Dialogue blocks are defined as `(begin <scope> dialogue <name>)` and executed using `(enter-dialogue <name>)` where `<name>` is the name of the dialogue. To leave a dialogue, we use `(leave-dialogue)` which will return execution to the previous block. While in a dialogue, the user's input will be evaluated be the included statements to determine the appropriate response.

To evaluate to the user's input, we can begin a statement with `case <pattern>` where `<pattern>` the same as what action blocks use. `case` will evaluate the user's last input and return true if the pattern is valid and false otherwise. Here's an example dialogue:
```
(begin local dialogue "test")
    (case "hello" | say "Hello!")
    (case "bye" "goodbye" | say "Until next time." | leave-dialogue)
(end)
```