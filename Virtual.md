A virtual function or virtual method in an OOP language is a function or method used to override the behavior of the function in an inherited class with the same signature to achieve the polymorphism.


*EXAMPLE*

'''cpp
Class Words{
**Private:**
   int cool;
   int nice;
**Protected:**
   string big;
**Public:**
   virtual void Ayo() = 0;
   Ayo(int);
friend Ayo;
};

Class Ayo::Words{

};
'''