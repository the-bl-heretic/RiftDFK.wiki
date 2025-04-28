# 🚀 Using RiftDFK

Hello and welcome to RiftDFK, the **Dynamic Force Kernel** for Unity!  
To install RiftDFK into your project and start using strong custom physics, follow these steps:

---

## 📦 1. Installing RiftDFK

1. Visit the **[RiftDFK GitHub Repository](https://github.com/the-bl-heretic/RiftDFK)**.
2. Press the **Code** button.

    ![Code Button](https://randomsomethings.net/img/code.png)

3. Choose **Download ZIP**.
4. Unzip the ZIP into your Unity project's `Assets/` folder under `Assets/RiftDFK/`.

✅ RiftDFK is now deployed in your project!

---

## 🔧 2. Initializing the Rift Kernel

The **Rift Kernel** is the core of RiftDFK — it handles all physical interactions.

> RiftDFK physics will not behave as expected without the Rift Kernel.

### How to add the Rift Kernel:

1. Launch Unity.
2. Go to **RiftDFK → Portal → Open Rift Portal**.
3. Make sure you **don't have anything selected** in the Hierarchy.
4. Press **Initialize Rift Kernel**.

✅ There will be a new GameObject called `RiftKernel` in your scene.

---

## 🧱 3. Creating Rift Bodies

**Rift Bodies** are physics objects that move, fall, collide, and respond to forces.

To make a Rift Body:

1. Open the **Rift Portal**.
2. Click on **Create Rift Body**.
3. A new Cube appears with the `RiftBody` component.

✅ The object now interacts with physics and is subject to forces being added.

---

## 🌌 4. Adding Gravity Forces

To utilize gravity:

1. In the Rift Portal, click **Setup Gravity Force**.
2. This creates an empty GameObject with a `GravityForce` component.
3. Attach it to your Rift Bodies or make it global.

✅ Your Rift Bodies will now be pulled downwards by gravity (or any custom gravity you specify)!

---

## 🧠 Core Concepts Recap

| Feature | Purpose |
|:--|:--|
| **Rift Kernel** | Updates and manages all Rift Bodies. |
| **Rift Body** | Custom physics object with mass, velocity, and forces. |
| **Gravity Force** | Applies constant directional force (e.g., Earth gravity). |

---

# 📚 Useful Notes

- You can set **Custom Gravity Zones** with the `RiftGravityZone` component.
- You can modify **Mass**, **Velocity**, and **Forces** through scripting or Inspector.
- Additional options like **Impulse Forces**, **Wind Fields**, and **Magnetic Zones** will be released in future versions.

---

# ❤️ Credits

- Made by **YOU**.
- Borrowed from bleeding-edge physics sandbox software like Bonelab, Boneworks, and native Unity physics.

---

# 🏷️ Version

Current Version: **RiftDFK 1.1.8 Beta**
