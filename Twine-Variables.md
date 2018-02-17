## What is it?
Twine variables are a feature added to the twine story creation. In essence, developers can keep track of certain 'states' for branching stories. An example for this might be keeping track of whether an NPC is 'happy' or not based on previous actions, and choosing subsequent actions based on this 'state'. This was added to facilitate more complicated stories to simplify the amount of branching twine nodes that might be required.

## The syntax
Assignment: `(($var:value))`
This is where we initially assign the variable.
Condition: `((if $var=value [[platform]]))`
This is where we check to see what the value is, and act according to what the value is.

## Example
Assignment: '(($happy:false))'

Condition: 

'((if $happy=true \[[happy platform\]]))'

'((if $happy=false '[[sad platform]]'))'
