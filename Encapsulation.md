Encapsulation is one of the fundamentals of OOP (object-oriented programming). It refers to the bundling of data with the methods that operate on that data. Encapsulation is used to hide the values or state of a structured data object inside a class, preventing unauthorized parties' direct access to them.


*EXAMPLE*

'''cpp
Class Words{
**Private:**
   **int cool;**
   **int nice;**
Public:
   Ayo();
   Ayo(int);
friend Ayo;
};

Class Ayo::Words{

};
'''