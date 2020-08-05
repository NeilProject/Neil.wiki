Neil has a constant named "Lua". All it contains is the contents of Lua's "_G" table. Neil's identifier system is completely separate from Lua's (security reasons), but you may still want to access Lua's own global variables directly. "Lua" allows you to.


~~~
Init
    Lua.print("Hello World")
    Lua.print(Lua.math.floor(15/2))
End
~~~

Now one note... Neil does not care about upper or lower case. So "end", "END", "EnD", "enD" etc, will all have the same effect. Lua DOES care about upper and lower case. So "LUA.print" will work but "Lua.PRINT" will not. 

### Can I still assign stuff to _G through "Lua"?

By all means... Although it can be handier to use "plua" variables for that, but as a rule, this should just work
~~~
Init
    Lua.num = 50
    COut(Lua.num)
End
~~~
vs
~~~
global plua num = 50
Init
    COut(num)
End
~~~
Both programs should have the same effect in both output memory management, and likely in performance as well... The Plua variant can even be a bit faster... I dunno... Never put that to the test, but does seem likely!
