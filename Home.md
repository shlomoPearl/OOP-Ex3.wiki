# Java VS Python:
## Comparing our Java program's performance to our Python program's performance
In this project, we tested the run-times, output correctness, and code writing efficiency of this project, with an almost identical project written in Java.  
In this test, we tested the run-times and outputs of the following algorithms:  
Loading a graph from a JSON file, saving a graph to a JSON file, finding the shortest path between two vertices, calculating a TSP route between a set of vertices, and finding a graph's center point.  
The tests were performed on three randomly generated graphs, each with 1000 vertices.  

### The testing computer's specs:  
  
**•	i7 intel processor gen 10**  
**•	4 cores**  
**•	8 logical processors**  
**•	16gb RAM**  

## The results of the comparison:  

![image](https://user-images.githubusercontent.com/73857923/147782934-f3466283-4dbb-464a-8303-4c06dacbad75.png)

![image](https://user-images.githubusercontent.com/73857923/147783041-e881ef8f-d24c-4b20-805f-134fed6fcc17.png)  

## Test conclusions:  
First, we need to approach "the elephant in the room": our Implementation of the TSP algorithm is different in this project than in the previous Java project.  
  
In the Java project, we Implemented an iterative, greedy algorithm that does not return the ideal result in every scenario, while in the Python project, we learned from our mistakes and fixed the bug. We implemented a recursive, greedy algorithm (meaning we are greedy from the end of the path and not from the beginning of it), which returns the desired results.  

This of course affected the correctness of the output as well as the integrity of the run-time comparison since we compared two different algorithms. But have no fear, this discrepancy is yet to be fixed (you have my word!).  

When examining the "lighter" algorithms, those which generally take a very short time to execute their task, it's hard to say with any certainty that the one program run's faster than the other, since the margins are so low and can be influenced by a number of different factors (e.g: unrelated processes running in the background).  

When looking at the center point algorithm, however, which is by far the "heaviest" of them all, we can see a big difference in performance. The Python program runs a lot slower than the Java one. 

<span style="font-size:larger;">**We did our research<sup>[1](#myfootnote1)</sup> and this is what we believe is the biggest factor that causes this:**</span>  

*"Python programs are generally expected to run slower than Java programs, but they also take much less time to develop. Python programs are typically 3-5 times shorter than equivalent Java programs. This difference can be attributed to Python's built-in high-level data types and its dynamic typing. For example, a Python programmer wastes no time declaring the types of arguments or variables, and Python's powerful polymorphic list and dictionary types, for which rich syntactic support is built straight into the language, find a use in almost every Python program. Because of the run-time typing, Python's run time must work harder than Java's. For example, when evaluating the expression a+b, it must first inspect the objects a and b to find out their type, which is not known at compile time. It then invokes the appropriate addition operation, which may be an overloaded user-defined method. Java, on the other hand, can perform an efficient integer or floating-point addition, but requires variable declarations for a and b, and does not allow overloading of the + operator for instances of user-defined classes."*  

<span style="font-size:larger;">**What we also learned from this experiment is:**</span>  

*"For these reasons, Python is much better suited as a "glue" language, while Java is better characterized as a low-level implementation language. In fact, the two together make an excellent combination. Components can be developed in Java and combined to form applications in Python; Python can also be used to prototype components until their design can be "hardened" in a Java implementation. To support this type of development, a Python implementation written in Java is under development, which allows calling Python code from Java and vice versa. In this implementation, Python source code is translated to Java bytecode (with help from a run-time library to support Python's dynamic semantics)."*  

<a name="myfootnote1">1</a>: https://www.python.org/doc/essays/comparisons
  

 
