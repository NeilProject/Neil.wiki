Groups are technically just classes, but with the difference that all their members are always static, regardless if the keyword "static" is used.


~~~
Group MyGroup

    String City = "Houston!"

    Void Go()
         COut(City," we've got a problem!\n")
    End

End

Init
     MyGroup.Go()
End
~~~


Why would you want to use groups? Simply put, for code cleanness. By grouping all variables and functions specified for one purpose together you can prevent any sort of confusion. Groups do support most things classes do, except of extensions (and therefore abstracts cannot be used in groups).

Constructors are possible in groups... In some ways even recommended.
~~~
Group CGroup

    Void Go()
       Print("All set! Let's go!")
    End

    Constructor
       Print("Constructor is running!")
    end

end

Init
    Print("Ready?")
    CGroup.Go()
    CGroup.Go()
End
~~~
Output in QuickNeil:
~~~
Ready?
Constructor is running!
All set! Let's go!
All set! Let's go!
~~~~

The constructor is called the first time a group is being addressed (the same happens with static constructors in normal classes). So that's why the Print("Ready?") instruction is executed first.... On the first CGroup.Go() call, the constructor is called first.... On the second CGroup.Go() call, the constructors is being ignored. 

Please note that in groups constructors cannot take any parameters (same goes for static constructors in regular classes).