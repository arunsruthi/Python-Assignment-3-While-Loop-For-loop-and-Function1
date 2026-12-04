**link..https://colab.research.google.com/drive/1ZKWoKJ_oKRNrWQn03t8Y7AKmCgOhiu89**<br>
# Python-Assignment-3-While-Loop-For-loop-and-Function1<br>
**Loops in Python**<br>
Loops are used to execute a block of code repeatedly until a condition is met or all items in a sequence are processed. The main types are For loops (iterating over sequences) and While loops (executing code based on a condition).<br>
**For Loop**<br>
For loops is used to iterate over a sequence such as a list, tuple, string or range. It executes a block of code once for each item in the sequence.<br>

n = 4<br>
for i in range(0, n):<br>
**While Loop**<br>
While loop repeatedly executes a block of code as long as the given condition remains true. When the condition becomes false, the line immediately after the loop in the program is executed.<br>

cnt = 0<br>
while (cnt < 3):<br>
    cnt = cnt + 1<br>
    print("Hello Geek")<br>

Output<br>
Hello Geek<br>
Hello Geek<br>
Hello Geek<br>
**FUNCTION**
n Python, a function is a reusable block of code that performs a specific task and only runs when called. Using functions helps organize your programs, break complex problems into smaller steps, and avoid repeating the same code.<BR>

**1. Defining and Calling a Function**<BR>

You create a function using the def keyword, followed by a name, parentheses (), and a colon :. The code inside the function must be indented. To run it, you call the function by its name followed by parentheses.<BR>
python
** Defining the function**<BR>
def greet():<BR>
    print("Hello, welcome to Python!")<BR>


cnt = 0 initializes the counter variable.
while (cnt < 3): runs the loop while the condition is true.
cnt = cnt + 1 increases the counter value by 1.
