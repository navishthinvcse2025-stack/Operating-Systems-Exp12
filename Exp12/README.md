# Exp12 - Page Replacement Algorithms

## Aim

To implement various Page Replacement Algorithms and determine the number of page faults generated during page replacement.

## Algorithms

1. FIFO - First In First Out
2. LRU - Least Recently Used
3. Optimal Page Replacement

## Programs

- fifo.c
- fifo.sh
- lru.c
- lru.sh
- optimal.c
- optimal.sh

## C Compilation

gcc fifo.c -o fifo
./fifo

gcc lru.c -o lru
./lru

gcc optimal.c -o optimal
./optimal

## Shell Execution

chmod +x fifo.sh
./fifo.sh

chmod +x lru.sh
./lru.sh

chmod +x optimal.sh
./optimal.sh

## Sample Reference String

7 0 1 2 0 3 0 4 2 3 0 3 2

Number of Frames: 3

## Page Faults

FIFO  : 10
LRU   : 9
Optimal: 7

## Result

FIFO, LRU, and Optimal Page Replacement Algorithms were successfully implemented using C programming and Shell scripting, and the outputs were verified.