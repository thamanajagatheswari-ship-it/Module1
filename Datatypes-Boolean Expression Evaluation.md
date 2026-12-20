
# Ex 1:Datatypes-Boolean Expression Evaluation in Python

## 🎯 Aim
To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

## 🧠 Algorithm
1. Set variable `a` to the result of the expression `0 == True`.
2. Set variable `b` to the result of the expression `False == False`.
3. Set variable `c` to the result of the expression `True + True`.
4. Set variable `d` to the result of the expression `False + 9`.
5. Print the value of `a` with the label "a is".
6. Print the value of `b` with the label "b is".
7. Print the value of `c` with the label "c:".
8. Print the value of `d` with the label "d:".

## 💻 Program
a = True
b = False

print("a and b:", a and b)          
print("a or b:", a or b)            
print("not a:", not a)             
print("(a or b) and not b:", (a or b) and not b)  

print("True + True:", True + True)         
print("True * 10 + False:", True * 10 + False)  
print("False - True:", False - True)        
print("(True + True) * 5:", (True + True) * 5)  

## Output

a and b: False

a or b: True

not a: False

(a or b) and not b: True

True + True: 2

True * 10 + False: 10

False - True: -1

(True + True) * 5: 10

## Result

The Python program successfully evaluated both boolean and arithmetic expressions using True and False:

Boolean expressions applied logical operators (and, or, not) to produce True or False values (a and b $\rightarrow$ False, a or b $\rightarrow$ True, not a $\rightarrow$ False, (a or b) and not b $\rightarrow$ True).

Arithmetic expressions treated True as 1 and False as 0, producing integer results (True + True $\rightarrow$ 2, True * 10 + False $\rightarrow$ 10, False - True $\rightarrow$ -1, (True + True) * 5 $\rightarrow$ 10).
