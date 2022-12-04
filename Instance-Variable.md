An instance variable is a variable which is declared in a class but outside of constructors, methods, or blocks. Instance variables are created when an object is instantiated, and are accessible to all the constructors, methods, or blocks in the class.

**EXAMPLE**

'''cpp
Class Words{
Private:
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