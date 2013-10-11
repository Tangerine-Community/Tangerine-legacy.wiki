This document describes what the timestamps represent how they're created and tips on interpreting them.

***

In Javascript, the most useful function for getting the time as a continuous number is `getTime()`. This returns milliseconds from the Unix epoch (1 January 1970 00:00:00 UTC).

When an assessment runs, every time the next button is pressed a timestamp with this number is created and added to a list. As this list grows it tracks the progress each screen took to complete.

This is fairly straightforward until you introduce randomized subtests. If subtests are given in 1, 2, 3 order, the timestamps will appear in 1, 2, 3 order, and there is no confusion. If the subtests are given in a 1, 3, 2 order, the timestamps still appear in a 1, 2, 3 order. This is an unfortunate side effect of the complexity involved.

Thankfully, durring analysis this doesn't present an intractable problem. 

First, the timestamps may be sorted, because we can trust that regardless of what subtests were run, they occurred linearly.

Second, the property order_map gives the exact order that the subtests took place in. In javascript, translating from one to the other looks something like this:

    // This comes out of the CSV, one for each record
    timestamps = [1*3e1, 2*3e1, 7*3e1, 3*3e1]
    order_map  = [0, 1, 3, 2]

    // This you have to provide
    subtest_names = ["one", "two", "three", "four"]
    
    // Functions to get information
    getNameAtIndex      = function(index) { return subtest_names[order_map[your_index]]; }
    getTimestampAtIndex = function(index) { return timestamps[order_map[your_index]]; }

In the end it's a simple mapping exercise. 