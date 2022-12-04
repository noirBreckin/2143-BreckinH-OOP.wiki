Polymorphism is a feature of object-oriented programming languages that allows a specific routine to use variables of different types at different times. Polymorphism is the ability of a programming language to present the same interface for several different underlying data types.


*EXAMPLE*

'''cpp
Class Words{
Private:
   int cool;
   int nice;
Public:
   Ayo();
   **Ayo(int);**
friend Ayo;
};

Class Ayo::Words{

};
'''