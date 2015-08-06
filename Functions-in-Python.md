as other programming age Python also have the function 

syntax:
<codeblock>
def function(par1,par2):
    instruction comes here
    return value
</codeblock>
e.g,
// function to calculate a^b using recursion in Python
def power(a,b):
    if(b==0):
       return 1
    else:
       return a*power(a,b-1)

p=power(5,2)
print(p)
