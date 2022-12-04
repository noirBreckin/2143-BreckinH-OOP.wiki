Multiple Inheritance is a feature of an object-oriented concept, where a class can inherit properties of more than one parent class. 


*EXAMPLE*

'''cpp
Class Words;
Class Letters;
Class Words{
Private:
   int cool;
   int nice;
Public:
   Ayo();
   Ayo(int);
friend Ayo;
friend Letters;
};

Class Ayo::Words{
   Words();

friend Letters;
};


Class Letters::Ayo::Words{
}
'''