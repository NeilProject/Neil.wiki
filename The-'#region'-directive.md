This feature is basically set up for the same reason as "#region" in C# or "#pragma region" in some versions of C++.

To place certain markers in your source code. Neil itself will only check if every region opened has also been closed. The feature has been made with the possibility in mind dedicated IDEs or very customizable IDEs could take advantage of this. 

~~~
#region Test
Void Hello()
    COut("Hello world\n")
End
#endregion
~~~
