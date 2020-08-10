When the #pure directive is used in your code Neil stops parsing it, and will copy it directly into your translation, just the way it is with no alterations (one exception, I'll discuss later) until the #endpure directive is found.

Please note, though that Neil has its own variable system, so if you want to use variables declared in Neil, you can use them in #pure blocks by typing them like this {$<identifier>$}


The script below was used by me to test the #pure directive
~~~
Void TestMe()
        Cout("What will happen if I am tested from within a #pure block?")
end

Init
        Print("Test within Neil")
        #pure
        print("Test within Lua")
        #endpure

        string H="Hello World"
        Print("Neil:",H)
        #pure
        print("Lua: ",{$H$})
        {$tEsTmE$}()
        #endpure
end
~~~

(The "TestMe" call was written in the pure-block the way it was, because I wanted to make sure that the case insensitivity would remain).


A few warnings are in order....
- #pure just takes over the scopes the way they were the directive was called. Neil has its own scope system, but #pure doesn't care about that (it doesn't care about anything at all for that matter), so it's better NOT to close scopes in #pure that were started outside of #pure, but also end all scopes started in #pure withing #pure or Neil won't understand it either.
- The protected identifiers within Neil will remain protected in #pure, however when you know how you can easily mess things up anyway.
- All in all NEVER use #pure unless you are an experienced user who knows what they are doing!