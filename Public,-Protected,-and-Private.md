Broadly speaking, public means everyone is allowed to access, private means that only members of the same class are allowed to access, and protected means that members of subclasses are also allowed.


*EXAMPLE*

'''cpp
Class Words{
**Private:**
   int cool;
   int nice;
**Protected:**
   string big;
**Public:**
   Ayo();
   Ayo(int);
friend Ayo;
};

Class Ayo::Words{

};
'''