Welcome to the Gesture-Recognition wiki!

# Spring Compressing  

![](https://github.com/sidewallme/Gesture-Recognition/blob/master/images/kinect.png)
**Step 1**  
Receive signal to start processing  

**Step 2**  
Start update min/max  

**Step 3**  
![](https://github.com/sidewallme/Gesture-Recognition/blob/master/images/squatting.png)
If the head height is bigger than the current minimum height plus threshold, than we can conclude that the user stops squatting and start to jump up.  
```C
while (head.y - min_height >= threshold){  
  send msg(min_height);  
}  
send signal(REACH_MIN) //squating is over  
GOTO step 4  
```

**Step 4**  
![](https://github.com/sidewallme/Gesture-Recognition/blob/master/images/jumping.png)
If the maximum height of (head,leftHand,rightHand) is smaller than the maximum height minus threshold, then we can conclude that the user already reached the maximum point and start to back to ground.  
```C
while ( max_height - max(head,leftHand,rightHand) >= threshold){  
  send msg(max_height);  
}  
send signal(REACH_MAX) //jumping is over  
```

**Step 5**  
Receive signal to end processing  