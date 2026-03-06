 pl2-assignment-1
Programming Languages Assignment – Euclid Algorithm, Euler Number Approximation, and Integer Properties.
This repository contains the coursework and assignments for BS in Data Science And AI. The purpose of this repository is to track my progress, manage version control for my coding projects.
 Contents
•⁠  ⁠Part 1: is_power_of_2(n)* - A recursive function to determine if a number is a power of 2.

How to Run
def is_power_of_2(n):
   # Base cases
    if n <= 0:
        return False
    if n == 1:
        return True
    
    #If there is a remainder, it's not a power of 2
    if n % 2 != 0:
        return False
    
    # Recursive step: keep dividing by 2
    return is_power_of_2(n // 2)
