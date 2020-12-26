Neil has support for the extension of classes, and to even partially override stuff in the process.
The "extends" keyword serves for that very purpose.

The script below was used to test this feature:
~~~VB
class Basis                                               
        int A = 30                                        
        string B                                          
        bool C                                            
                                                          
        void Hi()                                         
                print("Hello World!")                     
        end                                               
                                                          
        set string Prop                                   
                print("Prop set to ",value)               
        end                                               
                                                          
        get string Prop                                   
                return "Base"                             
        end                                               
end                                                       
                                                          
                                                          
class Uitbreiding extends Basis                           
        int D = 60                                        
        string E                                          
        bool F                                            
                                                          
        void GDay()                                       
                print("Guten Tag!")                       
        end                                               
        void Hi()                                         
                print("Hallo Welt")                       
        end                                               
        get string Prop                                   
                return "Extension"                        
        end                                               
end                                                       
                                                          
                                                          
init                                                      
        var tstb = new Basis()                            
        var tste = new Uitbreiding()                      
        tste.a = 120                                      
        print("Bas",tstb.a)                               
        print("Ext",tste.a,tste.d)                        
        tstb.hi()                                         
        tste.hi()                                         
        tste.gday()                                       
        tstb.prop="ONE"                                   
        tste.prop="TWO"                                   
        print(tstb.prop,tste.prop)                        
end                                                       
~~~
The output is:
~~~
Bas     30
Ext     120     60
Hello World!
Hallo Welt
Guten Tag!
Prop set to     ONE
Prop set to     TWO
Base    Extension
~~~

Abstract functions should be supported (although not yet fully tested)
~~~
class B
    abstract void MyMethod()
end
class E Extends B
    void MyMethod()
       print("Hi there!")
    end
end
~~~


Note: You cannot override static properties/methods, and groups can therefore not be extended.