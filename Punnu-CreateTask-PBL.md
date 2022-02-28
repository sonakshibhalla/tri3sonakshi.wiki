## [Brainstorm Ideas](https://github.com/sonakshibhalla/tri2_turtles.github.io/wiki/Collaborative-Create-Performance-Task-Punnu-and-Khushi#brainstorm-ideas)
## Final Evaluation: 
Our project will be a program that takes numbers in sequentially, and outputs the list back. If the user wishes so, the program will also output the mean, median, mode, and range of the list. The PBL feature is a website that has a replit embed of the above project.
### [Video](https://user-images.githubusercontent.com/89180494/155915919-f8ac501d-b33d-439d-ba4d-f182e6cb2883.mp4)
### [CB Question Answers](https://docs.google.com/document/d/19P_NDrXZ_NFkkli_6NGwtEJNkyfgAPhw-AvfYoUE5iQ/edit?usp=sharing)

## Requirements 
| Required Ideas  | Code Implementation |
| --------------- | ------------------- |
| Input (user input) | input() used in 3 sequence sections; "Add num?", "Which num?", & "See stats?" |
| Collection Type | a blank list (numList) is created at the start of the program. The sequencing sections add numbers into numList based off of user input. |
| Procedure/Function | def OR created at the start of the program to replace clunkiness of multiple checks in sequencing conditionals |
| Sequencing | if-elif-else statements (sequence section) to input() |
| Selection | if-elif-else statements (sequence section) & try: except: statements for int(input()) |
| Iteration | for loop (for x in numList) to print numList as a sequence of numbers (no brackets or commas) |
| Output | List: num1 num2 num3 etc. <br> Mean: num <br> Median: num <br> Mode: num <br> Range: num

## Links:
### [Repl](https://replit.com/@LordPotashmallo/CBCreateTask)
### [Code:](https://github.com/sonakshibhalla/tri2_turtles.github.io/commit/374fcb1c7469dcdf719072bddeaef3d168ea2c90)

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