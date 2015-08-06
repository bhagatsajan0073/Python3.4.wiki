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

   
      