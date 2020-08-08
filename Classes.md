Neil has support for classes....

The script below was used to test classes with the help of my QuickNeil tool
~~~
Class MyClass
        static int count = 0
        readonly int id
        string name

        static constructor
                Print("Oh, working with MyClass begins now? Cool!")
        end

        constructor(string aname)
                name = aname
                id = count
                count++
                Cout("Created record #",id," with name: ",name,"; Next record will be #",count,"\n")
        end

        get string Dump
                return "['" .. name .."', " .. id .. ", " .. count .. "]"
        end

        set string Dump
                if id+1<count
                   for i=1,80
                       cout(value)
                   end
                   cout("\n")
                end
        end

        void View()
                print("Rec ID:",id)
                print("Name:  ",name)
                print("Count: ",count)
                print("Dump:  ",dump)
                dump = "="
        end


end

Table List


Init
        Print("Creating objects!")
        List[1] = New MyClass("Jeroen")
        List[2] = New MyClass("Jani")
        List[3] = New MyClass("Nuke")
        Print("Show the results!")
        for i,v in ipairs(List)
                Print(i,v.id,v.Name)
                if v.Name=="Jeroen"
                        v.Name="Jeroen Broks"
                end
        end

        for i,v in ipairs(List)
                Print(i,v.id,v.Name)
                v.View()
        end
        cout("The count value is now ",MyClass.count,".\n\n")
end
~~~

A few important keywords within a class

## Static members
Just add "static" to the declaration, and the value will always be the same in all class members, not to mention you can even call them with the class itself.

## Abstract
WIP... Abstract can be used in combination with methods for extendable classes. Will be discussed when present!

## ReadOnly
ReadOnly variables can only be assigned during declaration and during the execution of the constructor. Please note that static readonly variables can only be assigned to during the STATIC constructor stage....

## Constructor
Constructor are special functions which get automatically called whenever a new object is created. Static constructors are called the first time a class is addressed and only has access to the static members.

## Destructor
Called when the object is destroyed by the garbage collector. Please note, that there's NO TELLING when this process takes place, as Lua handles this on its own, and Neil classes are dependent on Lua on this.

## Get/Set
The keywords "Get" and "Set" can be used to create properties, which behave as if they were variables, but they are actually functions. Get is called when you try to read the property and Set can be used to "define" a property (the function will receive it that the parameter "value").




# The keyword "Self"

Is used to address the class (in static calls) or the active object (in regular calls). As you can see, Neil is sophisticated enough to make the usage of "self" obsolete in most cases, however in any case of confusion, or when the object itself has to be sent somewhere, this variable is still worth a lot.