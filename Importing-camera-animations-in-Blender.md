1. Import both character model and suitable animation like Ultra Combo.  
2. Import camera animation. Select "Make New Armature" during import.  
![](https://cdn.discordapp.com/attachments/618339046401245184/641622367361171492/1.png)  
Don't forget to match UP-axis for both armatures. Rotate skeletons by 90 in "Rotation X".  
3) Select Camera and add "Child of" Object Constraint.  
![](https://cdn.discordapp.com/attachments/618339046401245184/641622504011726848/3.png)  
4) Set Camera Location and Rotation to 0.  
For some reason in some animations camera is upside down. Change Rotation Mode to "XZY Euler", Rotation Z to 180.  
Don't forget to adjust Camera's Focal Length and Clip End.  
![](https://cdn.discordapp.com/attachments/618339046401245184/641622605371015179/4.png)  
5) You need to animate Camera's Horizontal Rotation manually to match in-game animation, because this space is controlled by the game itself and not animated at all in animation files.  
![](https://cdn.discordapp.com/attachments/618339046401245184/641622723746856960/Final.png)  