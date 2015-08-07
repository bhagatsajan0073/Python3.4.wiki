creating class in python

#+BEGIN_EXAMPLE
  class employee:
    name=""
    salary=""
    age=""
    def __init__(self,name,age,salary):
       self.name=name
       self.salary=salary
       self.age=age
    def printEmp(self):
       print('(',self.name,',',self.salary,',',self.age,')')

  emp=employee("sajan kumar bhagat",22,30000)
  emp.printEmp()

#+END_EXAMPLE