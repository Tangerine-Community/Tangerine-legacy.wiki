_Note: this document refers to some old structures but is still kinda useful._


This document serves as a notepad for a specific collaboration effort. Here we take the specs given from our managers and translate them into language specific to the structure of the program, providing pseudo-code and specific variable and function names as needed.

---

#### Specs

  1. When the timer is set to over 60 seconds [_fet: recommend setting option in grid editor_], the screen should flash yellow 60 seconds after the timer has been started. At this time, a prompt should come up telling the enumerator, ‘Please mark the item the child is now attempting.’
  1. When the assessor marks this item, a blue outline should appear around that item. We save the index number of this item to the results.
  1. The sub-test continues as normal, (counting down, stopping, etc.).

First of all an object-wide variable needs to be set so that the original functionality will be preserved, except when this one variable equals true. Later we will want to make this variable editable by someone designing the assessment, but for now we can set the variable manually in `initialize()` something like `@captureItemAtMinute = true;`

Now every time the behavior of the grid needs to deviate from the original behavior we can check to make sure the `@positiveTimerMode` is true.

Later this can be a settable option in _GridPrototypeEdit.coffee_.

### Start a timer to count to 60

useful variable: `@timeElapsed` inside `updateCountdown()`

    ## Inside updateCountdown()
    
    if @captureItemAtMinute == true && @timerRunning == true && @timeElapsed => 60
      # Here you need flash yellow, show prompt, change mode to mark item at 60 and 
        save that to new variable and mark the item on the screen with a blue bracket.
      # After the item is marked the @mode should change back to "mark," restoring 
        the functionality of the original grid.

### Flashing yellow

**in app/js/helpers.coffee**

under the `Utils` class

copy `flash()` and make a "yellowFlash" function

use different color
  
### Displaying message

`Utils.midAlert ("Please mark the item the child is now attempting.")`
  
### Marking the item

this requires a different click handler for the `@mode`. Sometimes a click on the grid marks an item as incorrect. The way it's programed now, when the timer runs down to 0 a prompt asks you to select the last item. Now a click on the grid will cause the item to be marked. This is done by switching the `@mode` variable from "mark" to "last".

#####In `initialize()`

a `@modeHandlers` variable is set. It contains variables that point to different functions. This allows a call to `@modeHandler[@mode](args)` to be a different function if `@mode` is set to "last" or "mark". You will need a new hash key and function for `@modeHandler`, perhaps something like "attempted_minute."

### Saving the results

Every Subtest "Prototype" (survey, grid, id, etc.) has a `getResults` function that gets called when the next button is pressed we move on to the next subtest. This simply returns a JavaScript object that contains all of the information you want to save.

### Displaying the results

#####In _result/CSVView.coffee_

Since the output of the CSV column's is so important, these are handled differently for every prototype. Some information that is saved by the prototype is not displayed to users but only serves as an internal sanity check for us developers. The data that we chose to expose is decided here in the `render()` function. A `First we iterate over the first result to make a list of columns.
