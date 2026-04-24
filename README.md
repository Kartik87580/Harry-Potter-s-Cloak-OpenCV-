

````markdown
# 🧙‍♂️ Harry Potter's Cloak (Invisibility Cloak)

This project uses **OpenCV** and **NumPy** to create an **invisibility cloak effect** similar to Harry Potter's cloak.  
By detecting a specific red color range, the program replaces it with a captured background, making the red area appear invisible.

---

## 📌 Features
- Uses **OpenCV** for real-time video processing.
- Detects red color ranges using **HSV color space**.
- Removes the detected red area and replaces it with a background image.
- Simple and fun **computer vision project**.

---

## 🛠️ Requirements
Make sure you have **Python 3.7+** installed and install the required libraries:

```bash
pip install opencv-python numpy
````
```
---

## 📂 Project Structure

```
HARRY POTTER'S CLOAK/
│── app.py          # Main invisibility cloak script
│── background.py   # Captures the background image
│── image.jpg       # Saved background image (generated after running background.py)
│── README.md       # Project documentation
```

---

## 🚀 How to Run the Project

### **Step 1 — Capture Background**

Before using the cloak, capture the background image:

```bash
python background.py
```

* A live webcam window will open.
* Press **'q'** to capture the background.
* The image will be saved as `image.jpg`.

---

### **Step 2 — Run the Invisibility Cloak**

Now, start the main program:

```bash
python app.py
```

* Wear a **red cloak** or hold a **red object**.
* The red area will be replaced by the captured background, making it **invisible**.
* Press **'q'** to exit the program.

---

## 🧩 How It Works

1. **Capture Background** → Saves a reference image of the background.
2. **Convert Frame to HSV** → Makes color detection easier.
3. **Create Red Color Mask** → Detects the red cloak using defined HSV ranges.
4. **Morphological Transformations** → Removes noise from the mask.
5. **Replace Red Area with Background** → Combines the background and current frame.
6. **Display Final Output** → Shows the invisibility effect in real-time.

---

## 🎥 Demo Output

* When you wear a red cloak → **It disappears!**
* Other objects remain visible.
* Works in real-time using your webcam.

---

## ⚠️ Notes

* Make sure to wear **red-colored** clothing or use red fabric.
* The lighting should be good for accurate detection.
* If the cloak doesn't disappear properly, tweak the **HSV color ranges** in `app.py`.

---

## ✨ Author

**Kartik Jambucha**
📌 *Made with OpenCV & NumPy for fun and learning* 🚀


