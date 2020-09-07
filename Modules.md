Modules are basically just remote classes. 

MyModule.neil:
~~~
module

   void Hello()
       print("Hello World!")
   end

end
~~~

Main.neil:
~~~
#use "MyModule"
Init
  MyModule.Hello()
End
~~~

Modules are by default the same as groups, but they can also be used as classes

yModule.neil:
~~~
module class

   void Hello()
       print("Hello World!")
   end

end
~~~

Main.neil:
~~~
#use "MyModule"
Init
  Var M = new MyModule()
  M.Hello()
End
~~~

Please note that you cannot give modules a name. This is merely decided by the name of the file/bundle as is imported by the "#use" instruction. 

Now modules can also be imported to pure lua, like this:
MyModule.neil:
~~~
module

   void Hello()
       print("Hello World!")
   end

end
~~~
Main.lua:
~~~lua
Neil = require "Neil"
ImpMod = Neil.Use("MyModule")
ImpMod.Hello()
~~~



When it comes to defining the methods, fields and properties of a module this is the same as in normal classes and groups, so please look into that section for more information about that.