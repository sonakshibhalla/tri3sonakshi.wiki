## Final Evaluation: 
Our project will be a program that takes numbers in sequentially, and outputs the list back. If the user wishes so, the program will also output the mean, median, mode, and range of the list. The PBL feature is a website that has a replit embed of the above project.

## Requirements 
| Required Ideas  | Code Implementation |
| --------------- | ------------------- |
| Input (user input) | input() used in 3 if sections; "Add num?", "Which num?", & "See stats?" |
| Collection Type | a blank list is created at the start of the program, in which the sequencing sections add numbers in based off of user input. |
| Procedure/Function | def OR to replace clunkiness of multiple checks in if conditional |
| Sequencing | if elif else statements to input() |
| Selection | try except statements to int(input()) |
| Iteration | for loop to print list as a sequence of numbers (no brackets or commas) |

## [Code for Create Task Project](https://github.com/sonakshibhalla/tri2_turtles.github.io/commit/374fcb1c7469dcdf719072bddeaef3d168ea2c90):
## [Repl for Create Task Project](https://replit.com/@LordPotashmallo/CBCreateTask)
```{python}
from statistics import *

numList = []

print('Hello user! This program outputs the mean, median, and mode of your inputted list! Try it!')

def OR(input, first, second):
  bool = input == first or input == second
  return bool

while True:
  addInput = input('Would you like to add a number to the list? (y/n)')
  if OR(addInput, 'y', 'yes'):
    try:
      itemInput = int(input('What number would you like to add?'))
    except:
      print('Oh no! That wasn\'t an expected answer. Exiting...')
      break
    numList.append(itemInput)
    print('Number inputted.')
  elif OR(addInput, 'n', 'no'):
    print('Ok!')
    break
  else:
    print('Oh no! That wasn\'t an expected answer. Exiting...')
    break

mean = mean(numList)
median = median(numList)
mode = mode(numList)
min = min(numList)
max = max(numList)

print('The list is: ')
  for x in range(len(numList)):
    print(numList[x], end=" ")

statInput = input('Would you like to see the list and the stastistics of the list? (y/n)')

if OR(statInput, 'y', 'yes'):  
  print()
  print('The mean is ' + str(mean) + '.')
  print('The median is ' + str(median) + '.')
  print('The mode is ' + str(mode) + '.')
  print('The range is ' + str(min) + ' --> ' + str(max) + '.')
elif OR(statInput, 'n', 'no'):
  print('Ok! This is the end of the program.')