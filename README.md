# Circular Queue Implementation using Array

size = 5
queue = [None] * size
front = -1
rear = -1

def enqueue():
    global front, rear
    
    if (rear + 1) % size == front:
        print("Queue Overflow")
        return
    
    item = int(input("Enter element: "))
    
    if front == -1:
        front = 0
        rear = 0
    else:
        rear = (rear + 1) % size
        
    queue[rear] = item
    print(item, "inserted")

def dequeue():
    global front, rear
    
    if front == -1:
        print("Queue Underflow")
        return
    
    item = queue[front]
    
    if front == rear:
        front = -1
        rear = -1
    else:
        front = (front + 1) % size
        
    print(item, "deleted")

def display():
    global front, rear
    
    if front == -1:
        print("Queue is empty")
        return
    
    print("Queue elements:")
    i = front
    while True:
        print(queue[i], end=" ")
        if i == rear:
            break
        i = (i + 1) % size
    print()

while True:
    print("\n1.Enqueue 2.Dequeue 3.Display 4.Exit")
    ch = int(input# Data-structure-practical-program-28
