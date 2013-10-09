#Intent

This is meant to make writing logic statements a little easier for non-programmers, which technically is a misnomer since as soon as you start writing logic you're programming :)

#Inputs

The usualy starting place is the inputs that your expression will be receiving. An expression is the little bit of logic in a sentence. If it’s raining and I’m outside I’ll open my umbrella. The input variables are usually represented with `p` and `q` out of convention and the values are binary boolean logic values so `T` or `F`, true or false.

    p q	

This table starts with just two variables up in the heading. Then we can populate the table with truth (and falses)!

	p q
      T	
      F	
      T	
      F	
 
The last column is always the easiest. Just flip flop between true and false.

    p q
    T T	
    T F	
    F T	
    F F	

This is done. It's just a simple example to show you how to get started. At the moment it doesn't say or mean anything but it shows all the possible combinations of two variables. Remember how to make this table.

#Expression with constant

This next example will use a constant, but we do this all the time in Tangerine when we say something like `ResultOfQuestion("q1") is "1"` we could say true or T, instead of 1.

    p isnt T

The constant T always stays T, so we'll throw in the values for p and T at the same time.

    p isnt T
    T      T
    F      T

The cool part of this table is the operator(isnt or non equality), we'll just write the result under the operator itself. 

    p isnt T
    T   F  T
    F   T  T


Try to do this one for yourself on a piece of paper. Just write down 

    p and q
    
Then fill in columns for the input variables `p` and `q`. Make sure you list every possible combination like we did in the very first example. Then fill in the `and` operator's column last.
 
You should get something that looks like this.

    p and q
    T  T  T
    T  F  F
    F  F  T
    F  F  F

Voila, that's the truth table for the `and` operator. Now you know exactly when something will be true, or in the case of Tangerine's skip logic, when something will skip. And the best part is you've mapped every possible case. 

# More complications

Let's say we've already written some code that looks like this `ResultOfQuestion('Q1') is "1" and ResultOfQuestion isnt "2"`. But it's not doing what we want it to do and we have no idea why. We can diagnose what's going wrong and get a better understanding of what's really happening if we turn it into a truth table. From that point it's really obvious.

First we need to simplify things a little `ResultOfQuestion('Q1')` is going to be `p` and `ResultOfQuestion('Q2')` will be `q`. 

Now we have 

    q is "1" and p isnt "2"
   
Obviously since we have a 2 and we assume there are more values than T and F or even 0 and 1, we have to allow for our variables to become **all of the values in the question's options**. 

Let's say that in our survey's question the value of `q` can be either `0`, `1` or `9`, and `p` can be either `1`, or `2`. We'll simply populate our table with those values to begin.

    q is "1" and p isnt "2"
    0            1
    0            2
    1            1
    1            2
    9            1
    9            2

The constants are easy.

    q is "1" and p isnt "2"
    0     1      1       2
    0     1      2       2
    1     1      1       2
    1     1      2       2
    9     1      1       2
    9     1      2       2

There's a structure here that isn't apparent in the simpler examples. But now we have to ask, which operator do we do next? What really helps in this case are parens. So let's rewrite it to this `(q is "1") and (p isnt "2")`. PEMDAS, rememeber? It's kinda like that. Now it's obvious that we need to do the `is` or the `isnt` first because unless we know the result of those two things, we can't know what the `and` in the middle is taking for inputs. 

It's up to you which to do first. I'm going to do both at the same time because it'll be like magic for you the reader.

    (q is "1") and (p isnt "2")
     0  F  1        1   T   2
     0  F  1        2   F   2
     1  T  1        1   T   2
     1  T  1        2   F   2
     9  F  1        1   T   2
     9  F  1        2   F   2
 
Tada. Notice we're back to T and F again. All that's left to do is a simple and operation between the is and isnt columns.

    (q is "1") and (p isnt "2")
     0  F  1    F   1   T   2
     0  F  1    F   2   F   2
     1  T  1    T   1   T   2
     1  T  1    F   2   F   2
     9  F  1    F   1   T   2
     9  F  1    F   2   F   2

Notice there's only one case in which the entire expression returns true. Now we can look at the inputs and see if those are the inputs we want.

# Conclusions

Now you should be able to parse complicated logic by breaking it down into smaller more managable units and steps. This is literally what the computer is doing, so what better way than understand.

If the example table above was too complicated, you may be able to get away with a bit more simplification. And in truth it was. We're only interested in the cases where the input values either match our constants or they don't. 

So for example, 

if we remove most of the inputs for `p` and `q` 

and only using inputs that will evaluate to either true or false, 

we will get a truth table for

    (q is "1") and (p isnt "2")

that looks like

     (q is "1") and (p isnt "2")
      1   T 1    T   2   T   2
      1   T 1    F  not2 F   2
    not1  F 1    F   2   T   2
    not1  F 1    F  not2 F   2

Have fun.

# Assumptions

There are many ways of doing truth tables. This is the one I find the easiest. I assume you're writing these down on paper but you can type them out too as long as you're using a monospace or fixed-width font.