Easy:
~~~
    Void Hello()
       COut("Hello World\n")
    End


    Init
       Hello()
    End
~~~


It should be noted though that in Neil everything is local by default. If you want "Hello" to be globally accessible:
~~~
    Global Void Hello()
       COut("Hello World\n")
    End


    Init
       Hello()
    End
~~~


Now "Void" functions will just like in C not return any values (don't even try. Neil has been boarded up against that). Functions that will return a value then:
~~~
    Int Factorial(Int n)
        Assert(n>=0,"Invalid input for factorial")
        If n==0
            return 1
        End
        Return Factorial(n-1)*n
     End

     Init
       For i=1,10
           Print(i,Factorial(i))
       End
     End
~~~
