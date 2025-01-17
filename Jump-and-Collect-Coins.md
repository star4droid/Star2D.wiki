## **Make Your Player Jump & Collect Coins!** ✨💰  

**Hello, Konichiwa! 👋🤗**  
Ready to level up your game? 🚀 Let's hit the ground running (and jumping) in this awesome tutorial!  
*P.S. The tutorial project is available for download at the end. 😉*  

---

## 🔥 **What Are We Doing Today?**  
In the **previous tutorial**, we made our player move left and right. Cool, huh? But guess what? **It’s time to jump and get rich!** 🤑  
Yep, we’re making our player **jump** and **collect coins** like a pro! 🎮  

Here’s what the final game will look like:  
![Final Game Preview](https://github.com/user-attachments/assets/6126f2af-7a04-4e2c-8ae5-a2213d33abf2)  

---

## 🛠 **Important Notes**  
> You must use **version 10.0.0** or later because earlier versions are buggy. 🐛🚫  

---

## 🎯 **Let’s Get Started**  

### 1️⃣ **Remove Annoying Popups**  
Before we dive in, clean up your workspace! Get rid of those annoying messenger popups:  
![Removing Messenger Popups](https://github.com/user-attachments/assets/4505809a-8ec1-47b8-966a-d29079ef5d21)  

---

### 2️⃣ **Smooth Gameplay**  
Set the **player** and **ground restitution** to `0` to avoid bouncing when the player jumps.  
![restitution set to zero](https://github.com/user-attachments/assets/f2fcdf8c-b9db-410b-9f10-de925157aeb3)

---

### 3️⃣ **Add Game Elements**  
Create a **jump button**, **coin**, and a **text element** to display the number of coins. Place them like this:  
![Game Elements Preview](https://github.com/user-attachments/assets/70a17a37-93f8-423e-a820-643249c3dbfb)  

**For the coin:**  
- Go to `Properties > Gravity`.  
- Set **isSensor** to `true`.  
- Set its **type** to `KINEMATIC`.  

---

### 4️⃣ **Make the Player Jump**  
Select the **jump button**, then:  
- Navigate to the `*Events*` section.  
- Find the event `OnClick`.  
![OnClick Event](https://github.com/user-attachments/assets/08672576-80c6-4010-8478-04819f1fbe87)  

Add the following visual nodes to make the player jump:  
![Visual Nodes](https://github.com/user-attachments/assets/a0e4b477-5982-4fe2-b980-da734d996358)  

#### **Details**:  
- `applyForceToCenter`: Pushes the player with specific force `(x, y)` from the center.  
- `ifCollision`: Ensures the player can jump only when they are on the ground.  

> 🚀 **Now your player can jump!** Let’s make them rich. 💰  

---

### 5️⃣ **Enable Advanced Code Editor**  
If you’re on **Android 8+**, enable the **Advanced Code Editor** for scripting:  
- Go to the settings from the engine’s start screen.  
- Enable **Advanced Code Editor**:  
![Advanced Code Editor](https://github.com/user-attachments/assets/e18e8f68-4a2f-4f44-aa71-7f66592bc44b)  

---

### 6️⃣ **Add a Coin Counter**  
1. Select the **player**.  
2. Go to `*Events* > *Body Script*`:  
![Body Script Section](https://github.com/user-attachments/assets/b7196413-7465-406e-958c-3c631ca8fdd7)  

3. Add the following code:  
![Code Example](https://github.com/user-attachments/assets/9224a141-6fed-4176-95c4-7ff82aa23326)  

#### **Code Explained**:  
- Define a variable `int coins` to count the coins.  
- In `onCollisionBegin`:  
  - Check if the player collides with a coin.  
  - If so, **destroy** the coin, increment `coins++`, and update the text element to show the total coins.  

---

## 📥 **Download the Project**  
Click here to download the tutorial project:  
**[Download Platformer Tutorial Project](https://github.com/user-attachments/files/18461634/platformer-t4.zip)**  

---

## 🎉 **That’s All for Now!**  
Thank you for following this tutorial! 🤗 Stay tuned for more exciting updates, and keep creating awesome games.  

**We love you! Be careful out there! 😘💖**