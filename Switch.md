Lua doesn't support it, but Neil does... A "switch" statement.

The script below was used to test it:
~~~
// File E:/Projects/Applications/Lua/Neil/Test/Switch_Test.neil
// Created: 8/13/2020 4:11:28 PM

Init
     for i = 1,20 
	Cout(i,"\t")
	Switch i
		case 1
			Print("One")
		case 2
			Print("Two")
		case 3
			Print("Three")
		case 4
			Print("Four")
		case 5
			Print("Five")
		case 6
			Print("Six")
		case 7
			Print("Seven")
                    FallThrough
		case 8
			print("Eight")
		case 9
			print("Nine")
		Case 10
			print("Ten")
		case 11 12
			Print("More than ten")
		default
			Print("Too much for me")
	End
   end
end
~~~

Switch opens the switch scope (duh)... And then with case you can set the cases without a ":" at the end! Multiple cases is just possible by putting them in one case line, without any spaces or anything. A limitation is that only constant values can be used in cases, so that limits its use to numberic checks, boolean checks and string checks. Constant identifiers cannot be used for cases, macros can, so if you really need so use something like that, macros must do the job.

As I hate having to place "break" at the end of every case line, and the cases in which you can safely leave it out (or even have to), the keyword "fallthrough" has been added. One important note though, fallthrough requires an underlying engine which uses Lua 5.2 or later. If the underlying engine uses any Lua version older than that, using "fallthrough" will cause an error. Neil is however able to handle switch scopes without fallthrough just fine on older Lua versions (as it will then use an alternate way of translating).


Also note that all "case" and "default" blocks are scopes on their own. In other words, any locals declared within them will only live inside that mini scope. In case you need that, it's handy to know.