Welcome to the Gesture-Recognition wiki!

# Gesture-Recognition

Step 1  
Receive signal to start processing  

Step 2  
Start update min/max  

Step 3  
```C
while (head.y - min_height >= threshold){  
  send msg(min_height);  
}  
send signal(REACH_MIN) //squating is over  
GOTO step 4  
```

Step 4  
```C
while ( max_height - max(head,leftHand,rightHand) >= threshold){  
  send msg(max_height);  
}  
send signal(REACH_MAX) //jumping is over  
```

Step 5  
Receive signal to end processing  
