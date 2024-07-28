1. Import both character model and suitable animation like Ultra Combo.  
2. Import camera animation. Select "Make New Armature" during import.  
![image](https://github.com/user-attachments/assets/9d8b5d83-a965-43b3-badc-b6a9776dc2c9)  
Don't forget to match UP-axis for both armatures. Rotate skeletons by 90 in "Rotation X".  
![image](https://github.com/user-attachments/assets/6b446562-34a2-4376-b70b-747a4598b8b3)  
3) Select Camera and add "Child of" Object Constraint.  
![image](https://github.com/user-attachments/assets/a4921e19-7860-4b0a-8b6e-af396f7103d6)  
4) Set Camera Location and Rotation to 0.  
For some reason in some animations camera is upside down. Change Rotation Mode to "XZY Euler", Rotation Z to 180.  
Don't forget to adjust Camera's Focal Length and Clip End.  
![image](https://github.com/user-attachments/assets/61a08dc2-9909-4bd8-b1c0-ff7d2475402c)  
5) You need to animate Camera's Horizontal Rotation manually to match in-game animation, because this space is controlled by the game itself and not animated at all in animation files.  
![image](https://github.com/user-attachments/assets/582a5fe8-7def-4922-8197-705a386fc460)  