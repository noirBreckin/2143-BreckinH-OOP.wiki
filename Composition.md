Composition is one of the fundamental concepts in object-oriented programming. It describes a class that references one or more objects of other classes in instance variables. This allows you to model a has-a association between objects. You can find such relationships quite regularly in the real world.


In this example, ayo is composed of words and has access to methods and variables of words.

'''cpp
Class Words{
Private:
   int cool;
   int nice;
Public:
   Ayo();
   Ayo(int);
friend Ayo;
};

Class Ayo::Words{

};
'''