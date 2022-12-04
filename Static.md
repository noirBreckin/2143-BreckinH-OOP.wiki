When we declare a member of a class as static it means no matter how many objects of the class are created, there is only one copy of the static member. A static member is shared by all objects of the class. All static data is initialized to zero when the first object is created, if no other initialization is present.


*EXAMPLE*

'''cpp
Class Words{
**Private:**
   int cool;
   int nice;
**Protected:**
  *static string big;*
**Public:**
   Ayo();
   Ayo(int);
friend Ayo;
};

Class Ayo::Words{

};
'''