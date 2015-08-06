1. list identified by []
   
   l=['sajan','kumar','bhagat','rnd','Python','list']
   
   a) accessing the elements at specified index in the list 
   l[index_to_access]
   
     eg.

     print(l)
     print(l[4])
     print(l[2])

   b) Adding and removing items
    
      to add use l.append("item_to_add")
      to remove use l.remove("item_to_remove")

      eg.
      l.append("appending")
      l.append("remove")
      print(l)

   c) Sorting lists
      We can sort the list using the sort() function. 

      eg.
      l.sort();        # sorts the list in alphabetical order
      l.reverse();     # sorts the list to reverse order


      * point to note 
      # A-Z comes before a-z while sorting i.e ['bhagat','sajan','Python'].sort()
        gives the result ['Python','bhagat','sajan']


2. The tuple data structure is used to store a group of data.  
   The elements in this group are separated by a comma. Once created, the values of a tuple cannot change

   identified by the ()

   t=('sajan','kumar','bhagat')
    
   if tuple t contains only single element then must to use , after element in-order to access it 
   for e.g
   t=('sajan',)

   when tuple contains more then one elements , is not needed as shown above in tuple t.

   a) accessing the elements of tuple 
      print(t[2])
   b) Assignment 
      If you want to assign multiple variables at once, you can use tuples:
      
      for e.g.
#+BEGIN_EXAMPLE
         personalInfo=('sajan','bhagat',22,'male')
         fname,lname,age,sex=personalInfo 
         print(fname)
         print(lname)
         print(age)
         print(sex)
#+END_EXAMPLE
    c) Append to a tuple in Python
       
        personalInfo=personalInfo+('sector 22 guraon','Haryana',122015)
        print(personalInfo)
    
    d) Converting between tuples and list
       l=[1,2,3,4,5,6,7]
       t=tuple(l)
       print(t)         #  (1,2,3,4,5,6,7)  converted to tuple 
       print(list(t))   #  [1,2,3,4,5,6,7]  converted to list again

   
    e) converting tuple to string  
       If your tuple contains only strings (text) you can use:

       personalInfo=('sajan','bhagat',22)
       str=''.join(personalInfo)
       print(str)   # sajan bhagat 22
       
   f) sort a tuple 
      tuple does not have a sort method like list but it can be sorted using sorted() of python which                     
      returns a list that can be casted back to tuple by tuple()

      e.g,

       personalInfo=('sajan','bhagat',22)
       personalInfo=tuple(sorted('sajan','bhagat',22))
       print(personalInfo)

  g) length of tuple or size of tuple 
     
     personalInfo=('sajan','bhagat',22)
     print(len(personalInfo))


3> Dictionary 
    
    A dictionary can be thought of as an unordered set of key: value pairs. 
    A pair of braces creates an  empty dictionary: {}.  
    Each element can maps to a certain value.  An integer or string can be used for the index.   
    Dictonaries do not have an order. Let us make a simple dictionary:

      dicAlias={} # aliasis dictionar 
      dicAlias["ls"]="ls -ltr"
      dicAlias["p"]="print"
      dicAlias["e"]="echo"
      dicAlias["cls"]="clear"

    a) Accessing the dictionary value by key
     
      print(dicAlias)   # {'e': 'echo', 'ls': 'ls -ltr', 'p': 'print', 'cls': 'clear'}
      print(dicAlias["ls"]) # 'ls -ltr'
      print(dicAlias["p"]) # 'print'
      print(dicAlias["cls"]) # 'clear'

   b) Manipulating the dictionary

      dic={}
      dic["name"]="sajan"
      dic["age"]="22"
      dic["sex"]="male"
      dic["address"]="sector 22B Gurgaon"
      dic["city"]="delhi"
      print('initial dictionary')
      print(dic)
      print('add key value pair')
      k=input('enter key')
      v=input('enter value')
      dic[k]=v
      print('modified dictionay')
      print(dic)
      print('delete key value pair city')
      del dic["city"]
      print('modified dictionay')
      print(dic)
      print('modified dictionay value for name key')
      dic["name"]="sajan kumar bhagat"                
      print(dic)

      output of above is as follow 
      initial dictionary
      {'address': 'sector 22B Gurgaon', 'sex': 'male', 'age': '22', 'city': 'delhi', 'name': 'sajan'}
      add key value pair
      enter key city 
      enter value delhi
      modified dictionay
      {'address': 'sector 22B Gurgaon', 'sex': 'male', 'age': '22', 'city': 'delhi', 'name': 'sajan'}
      delete key value pair city
      modified dictionay
      {'address': 'sector 22B Gurgaon', 'sex': 'male', 'age': '22', 'name': 'sajan'}
      modified dictionay value for name key
      {'address': 'sector 22B Gurgaon', 'sex': 'male', 'age': '22', 'name': 'sajan kumar bhagat'}

       
