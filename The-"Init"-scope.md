By default Neil has been configured not to allow any instructions in the "ground scope"... that is the basic scope of you script, so to speak (I do not speak of the "global scope" as C-coders would, as the stuff declared here is not global unless the keyword "global" is used, but then again, any scope can be used to create globals.

I did this out of protection reasons. Lua can get (especially where globals are concerned) lose the way a bit about the order in which stuff is declared. 

Init is just a Void-function that takes no parameters. Once the script has been fully translated, an extra request will be added to it to run all Init functions in the same order as they were created and to dispose them immediately after that. For quick CLI based scripts nice to get stuff running, for call-back based scripts nice to get configuration done before the script is given to the main system. That was the basic idea at least. 

There is no limit to the number of Init functions (well, no official limits, as any system has its limits eventually), so you can make as many Init functions as you think you need. You cannot call them manually. They are all called after the translation has been compiled by Lua, and that's it. 

QuickNeil uses these as a kind of alternate "int main()" function to speak in C-Equivalents, and other engines as "func Init()" to speak in Go equivalents...

And that's all there's to it.