Please note, don't confuse "Import" with the routine including modules, or libraries or whatchammacallit. Neil uses "#use" or "Neil.Use()" for that.

Import takes a true Lua identifier and will make Neil handle it as it's own. Normally Neil simply substitutes all identifiers you put in code with the references to its own identifier system (part of the secret of the strongtyping lines in there). But of course the true Lua identifiers are still there.

You can work on several ways:
~~~
Init
   import _VERSION
   Print(_VERSION)
End
~~~
Please note imported variables are case insensitive so this would have worked as well:
~~~
Init
   import _VERSION
   Print(_version)
End
~~~

If you'd like to use a different name for the Lua Identifier, hey be my guest:
~~~
Init
   import LV _VERSION
   Print(LV)
End
~~~

Now "Import" normally creates the the Neil references as locals within the scope in which it is used. But a global import is possible:
~~~
Void NothingAtAll()
    import global LV _VERSION 
End

Init
    print(LV) // This will work! With or without the NothingAtAll function being called!
End
~~~


It should be noted though that using "import" is playing with power. It's very easy to destroy Lua's integrity this way:
~~~
Init
   import P print
   P("Hello World")
   P = 2445 // This WILL kill "print"
   P("Hello World") // Ooops! Won't work! And since "print" is a global standard function in Lua, the damage is permanent, well at least until you quit that Lua State.
   // BTW. The same risk is there when using plua variables, although #pluaprefix can "protect" you there. Import has no such protections for obvious reasons.
End
~~~


Now import, and this is where things can get really interesting, can also go beyond the bounds of a normal Lua identifier. Like this:
~~~
Init
   import CallMe "myobject:mymethod"
   CallMe("Hello!")
End
~~~
Providing a table named "myobject" has been declared, and a function named "mymethod" has been attached to it as a method, Neil will make the stuff happen. Take note of the fact that I used quotes. This is important or Neil can get a little bit confused and that will lead to very surprising outcomes!



Okay, and this is for the people who are really pro in using Neil... If you are not sure about how to use Neil, I strongly recommend against stunts like these:
~~~
Init
        import t "ipairs {1,2,4,9,20}"
        for _,i in t
                Print(i)
        End
End
~~~

Yes folks, Neil doesn't care about anything here, so stunts like that will do the trick. Neil even wouldn't recognize Lua keywords through Import, so when not used carefully you can make Neil confuse the hell out of Lua. Use with care, folks!