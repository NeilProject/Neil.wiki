See below the dumb from my [Kitty](https://github.com/Tricky1975/kitty) tool for the test script I used for Try and Catch:

![image](https://user-images.githubusercontent.com/11202073/90245393-e16d7700-de32-11ea-90ea-28b506dd190a.png)


I suppose for those who have already been messing with "Try" and "Catch" in languages such as C# and Python (although "catch" is in Python "Except" but who freaking cares?) need no introduction to Try and Catch.

When an error happens while in a "Try...Catch" scope, the system will execute whatever is in the Catch scope. Optionally an identifier can be given to Catch and then some error data will then be given.

When this document was set up the variable contains three fiends. "Message" containing the error message itself, "TraceBack" containing the traceback, and "Count" containing the number of how many exceptions have already been generated (that is when caught with Try...Catch, or with createing an Exception manually).... E.Count (assuming you used "E" as your exception variable) can also be written as #E if you have Lua 5.2 or later. 

For advanced users there's also the "Info" member, which is an array of information gathered by Lua of all running function instances. I must note here, that in order to prevent infinite loops (or loops that can otherwise take very extremely long), this array never goes beyond level 1000 (some tests on this routine did create infinite loops somehow. Although those tests were run on internet playgrounds, as I am astounded by the many levels I saw without causing stack overflows, to be honest).



## The #nocatch directive

When you put in #nocatch then try and catch will become disfunctional. In other words, the Try command will be ignored, as well as the entire scope defined in Catch (although compiler errors are still possible, as the ignoring is merely an execution thing). Using #nocatch can increase the performance of your script a little. You can turn "#nocatch" off by typing "#nocatch OFF" (any other value than OFF or FALSE will turn it on).
WARNING! #nocatch takes no stock of the scope it's been defined in, and using it in the middle of a Try..Catch scope will definitely produce an error! So don't folks... just don't... I recommend to only use it on the top of your script anyway to prevent any confusion later!


# Note

There is NO support yet for "Finally", which I do regret, but at the present time I don't really know what the best approach for "Finally" support would be. The keyword "Finally" is already present in Neil, but using it will cause a translation error. 

You can of course, still define some defer calls in order to get "Finally" done in the meantime as a kind of alternative, although I do realize this is by far not the most desirable approach.