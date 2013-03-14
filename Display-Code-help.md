Here you will find recipes on how to achieve common tasks using the action on display code.

This is an advanced feature intended for use only by those familiar with the basics of the Tangerine data model and framework.

# Recipes

## Temporarily saving data

To save the value `tangerine` under the key `fruit`

    Utils.data("fruit", "tangerine")

To retrieve the value later simply reference your key with the same data function

    Utils.data("fruit")

This will return the value `tangerine`. This data will be saved for the duration of one assessment, after which, all data would be reset. This means that this will not persist information across assessments. 


## Choosing randomly

When you have a list of items you can pick one randomly using native javascript functions. The first thing you need is an `Array` of values. You can create this multiple ways.

    averages = [14, 43, 13, 22]
    fruits = ["tangerine", "citrus", "lemon", "grapefruit"]
    names = [ResultOfPrevious("name_1"), ResultOfPrevious("name_2"), ResultOfPrevious("name_3")]
    
Generating random numbers is easy using javascript's Math object.

	Math.floor( Math.random() * 5 )

That generates a number from 0 to 4 (0-4 is 5 numbers in total). Floor is used to round down to the next lowest number. This is ok because with javascript arrays, the first element is referenced by 0. (e.g. `fruits[0]`, which returns "tangerine")

Putting these together we get

    names = [ResultOfPrevious("name_1"), ResultOfPrevious("name_2")]
    randomName = names[ Math.floor( Math.random() * names.length ) ]
    
`names.length` gives the number of elements contained in the names array.

At this point randomName would be a name selected at random. For convenience `Utils.data` would be able to save this for future use.
