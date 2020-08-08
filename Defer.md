Defer is a keyword which pushes functions calls to the end of the function in which the defer request has been done.

The script below was used to test this system
~~~
void TestD()                                    
        defer Print("4")                        
        defer Print("3")                        
        defer Print("2")                        
        defer Print("1")                        
        Print("0")                              
end                                             
                                                
                                                
Init                                            
        defer Cout("End of the road!","\n")     
        TestD()                                 
End                                             
~~~

And the output will be
~~~
0
1
2
3
4
End of the road!
~~~
As you can see, the "defer" calls were saved for last. Also note that all defer calls done in the TestD() function are at the end executed in REVERSED order. This should work out both when the function call ends due to simply reaching the end of the function, as well as when a function call is terminated by a "return" request. Within methods of a class, group or module, "defer" should work all the same.

Please note, defer can only be used for function calls.... so "defer a=a+1" or "defer a++" is not going to work. And not you can also not catch any returned values from the deferred function calls.

"Defer" can get you some trouble out of hands when it comes to stuff that must be unloaded before a function ends, since the Lua garbage collector can only clean up its own shit, but not that of underlying APIs. Defer can help you to make sure such unloads still take place. Please note that "defer" will not affect errors. If your script crashes due to an error, the deferred calls are lost... You should always take that in mind.