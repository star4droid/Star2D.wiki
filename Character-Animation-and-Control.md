# Hello Again 🤗✨

Welcome to another exciting tutorial! 🎉 In our previous tutorial, we simply added a background and some color. But let's face it — our scene was a bit... lifeless. 🫤  
**Today, we're going to change that!** 🌟  

## What are we going to do? 🤔  
🎮 **Let's add character animations and button controls!** 🎉  

![preview video](https://github.com/user-attachments/assets/ceffc932-b7b3-4d4b-9f31-fb23aa8afe36)

---

### 1️⃣ **Create the Scene**  
First, set up a scene with the following structure:  
- **Right and Left Buttons** 🕹️: These should be in **z-index 5** (or more) so they're on top.  
- **Player** 🕺: Set at **z-index 3**, behind the buttons.  
- **Ground** 🌍: At **z-index 2**.  
- **Background** 🌅: At **z-index 0**.  

📌 **Tip**: The buttons should be of type **UI** (if you're unsure about types, refer to the previous tutorial).  

The result should look something like this:  
![Scene Setup](https://github.com/user-attachments/assets/5eb5589a-4f56-4873-8be6-6217202a3355)  

---

### 2️⃣ **Add Button Controls**  
#### Left Button  
1. Select the **left button** by clicking on it.  
2. In the **Events** section, modify `onTouchStart` like this:  
![onTouchStart Event](https://github.com/user-attachments/assets/1d9e227c-d6b0-4aae-a5aa-c9841abd63ec)  

🔧 **What It Does**:  
The `setLinearVelocity` node makes the player move in a specific direction. The result? A smooth movement like this:  
🎥  
![XRecorderLite_14012025_170956](https://github.com/user-attachments/assets/de49c7b4-07c3-4475-9d04-bea2f556a544)

3. Next, in the `onTouchEnd` event, add the following:  
![onTouchEnd Event](https://github.com/user-attachments/assets/3b1bac0c-1d36-4d23-87b1-bb3ece279aae)  

🔧 **Why?**: When the user lifts their finger, the player stops moving.  

#### Right Button  
Repeat the above steps for the **right button**, but change the `setLinearVelocity` value from **25** to **-25**.  

---

### 3️⃣ **Add Player Animations** 🎥  
#### Create the Animation  
1. From the **top bar**, choose the **file icon**:  
![File Icon](https://github.com/user-attachments/assets/1f376dcf-0e84-435d-9bce-ce1e0f7cc410)  

2. Go to the **anims** section and click the **( + ) icon** to add a new animation. Name it **"walk"**:  
![Add Animation](https://github.com/user-attachments/assets/a51b5352-3d46-4f05-a870-804c12bd8d1e)  

3. Click the new animation to modify it. Use the **Animation Editor** to add frames by selecting them:  
![Animation Editor](https://github.com/user-attachments/assets/27db9a53-fd91-4c90-9881-6cff4d552348)  

#### Implement the Animation  
Modify `onTouchStart` to start the animation. Use the `setScaleX` node to flip the animation for the left direction (`-1`) or the right direction (`1`):  
![Animation Direction](https://github.com/user-attachments/assets/0325f469-40f5-4dea-82e4-3abc92e64d54)  

🎥 **The result should look like this**:
  
![final video](https://github.com/user-attachments/assets/ceffc932-b7b3-4d4b-9f31-fb23aa8afe36)

---

### **Summary** ✍️  
- `onTouchStart`: Triggered when the user touches the element.  
- `onTouchEnd`: Triggered when the user releases their finger.  
- **Nodes**:  
  - `startAnimation`: Starts an animation.  
  - `setImage`: Sets an element's image (can stop animations too).  
  - `setLinearVelocity`: Moves an element at a specified speed (requires a physics item).  

---

🎉 **Congratulations!** You've taken your first steps toward creating an interactive game. 👏 Keep following the tutorials to learn:  
- Making the player jump  
- Collecting coins  
- Implementing health systems  
- Shooting bullets  
- Adding texts, progress bars, and more exciting features!  

**Stay tuned for more!** 🚀✨  
📚 **Star2D Evolution Wiki** 📚