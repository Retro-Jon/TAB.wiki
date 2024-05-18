TabScript is an interpreted language written with the purpose of simplifying the logic needed to write interactive fiction.

# Statements
A statement is written between parenthesis. Multiple commands can be used in a single statement with the `|` operator. If the command on the left returns `false` or fails for any other reason, execution of the current statement stops and continues to the next statement.

Statements cannot be nested, so anything resembling the following is invalid:
`(say "Hello" | (say "Error"))`

Spaces are required between commands, values, and operators.

# Code Structure
Indentation is not required and is only recommended to aid readability.

## Sections
In Tabscript, your code is divided into sections with `.section` followed by the name. At minimum, your code must have a start section, written as `.section start`. A section ends when another one begins and execution doesn't flow into the next defined section.

## Blocks
Before writing statements, you must define a block within the section. Each block needs a scope, either `local` or `global`. Replace the `<scope>` in the examples with `local` or `global`. `local` is used for a block which only executes within the current section. `global` is used for a block that executes everywhere after TAB enters the section where it is defined. Blocks are ended with `(end)`.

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
# User Data
Let's assume that we're writing an RPG for the following sections.

## Item
`(item <name> <value>)`

An item is used to store a single piece of data. If we want to store the user's health, we can write the statement `(item "health" 10)`. To store their character's class, we can write something like `(item "class" "wizard")`.

## List
`(list <name> <item> <value>)`

A list is used to store a set of related integer values, such as a the user's stats. Here's an example: `(list "stats" "HP" 3 "MP" "XP")`. Notice how only "HP" has an integer written after it. This means that "MP" and "XP" will default to 0. A list item can also use negative integers.

## Inventory
`(inventory <name> <item> <quantity>)`

An inventory is used to store positive, non-zero quantities of items. If an item's quantity ever reaches zero or less, it's automatically removed. We can create an inventory with the following: `(inventory "bag" "water" 2 "food" "battery" -2)`. Like the list, an item without a values will default to 0 but in this case, the item will be removed. The items "food" and "battery" will be removed because "food" defaults to 0 and "battery" is less than 0.

## Inserting data
```
(insert <list|inventory> <item> <value>)
```

We can insert a new items in a list or inventory with the insert command. <value> can be omitted and it will default to 0. Keep in mind that the inventory will automatically remove items with a 0 or negative quantity.

## Removing data
`(drop <list> <item>)` will remove `<item>` from `<list>`.

`(drop <inventory> <item> <quantity>)` will remove the `<quantity>` of `<item>` from `<inventory>`.

`(drop-all <list>)` will clear all items in `<list>`.

`(drop-all <inventory> <item>)` will remove all of `<item>` from `<inventory>`.

`(delete <data>)` will delete `<data>`. If we have an inventory called "bag", we can write `(delete "bag")` to delete the entire inventory from user data. We can delete any type of data including items, lists, and inventories.

## Using data
To substitute the value of a data entry, we can prefix the name of our data with `$`. Assuming we have the item name and want to print the value, we can write `(say "Hello $name")`. `$name` will be replaced by the value of `name`.

To use a value in a list or inventory, we write `$<name>:<item>` where `<name>` is the name of the list or inventory and `<item>` is the specific piece of data.

We can also use `$<name>` on its own where `<name>` is the name of a list or inventory to get the names of the items in the inventory.

# Section Data
Sometimes we need to temporarily store a value for performing calculations or other purposes.

Variables are deleted after leaving the current section.

## Creating a Variable

To create a variable, we write `(create <name> <value>)` where `<name>` is the name of the variable and `<value>` is what is stored in the variable. `<value>` can be anything but keep in mind the use case. `<value>` cannot be omitted.

## Using a Variable

To use a variable, we write `@<name>` where `<name>` is the name of the variable. Let's say we have a variable named `result` and we want to print it. We can write `(say "@result")` to print the value of `result`.

# Conditions