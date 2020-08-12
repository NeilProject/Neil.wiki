In Neil we speak of the "ground scope" when it's in the main code without outside functions classes or whatever. I don't speak of a "global scope" as is common in C and C++, because the declarations living there are not "global" unless the "global" keyword has been used. That keyword can also be used within function scopes btw, although I recommend against it.

The reason "return" can be used here has a bit to do with a few things in which Lua has been setup. Overall when importing other scripts with #use all global declarations inside that script will be copied into the calling script too, and if you have "modules" set up they will be returned and be assigned to a global variable based on the #use command, like so:
~~~
#use "mylibrary"
Init
    mylibrary.Hello()
End
~~~

In a more advanced use you can work outside the #use directive (only recommendable when the script you call contains neither globals nor macros) and then you can work like this:
~~~
var A = Neil.Use("mylibrary")
Init
   mylibrary.Hello()
End
~~~

You can also want your used file to return something else but a premade group (what modules are). And that's where "return" can come in the ground scope.

MySum.neil
~~~
   int S(int a,int b)
       return a+b
   end

   return S
~~~
~~~
#use "MySum"
Init
   print MySum(4,5) // outputs 9
End
~~~

Now in the ground scope you can put in multiple return commands, and even put some defintions and stuff between them (which would inside functions normally not be allowed). Neil will move all these return commands to the end of the script and after all Init functions have been executed and wiped, the stuff will be returned in the same order as they were called. Now multiple returns are not very handy for #use, as that directive only picks up the first and ignores the rest, but when using Neil.Use() this can have some nice effects.

MyStuff.neil
~~~
return "A small step for man","but a giant leap for mankind!"
~~~
~~~
Init
    For _,s in ipairs { Neil.Use("MyStuff") } 
        Print(s)
    End
~~~
Output:
~~~
A small step for man
but a giant leap for mankind!
~~~



One final note.... If no returns are done, the boolean value "true" will be returned.... Never make a function return "false" or "nil"... those two values will be ignored and be replaced by "true", or may even lead to errors or other kinds of unwanted behavior. So, don't! Just don't!