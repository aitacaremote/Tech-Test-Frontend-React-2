# **Aitaca Frontend Developer Test**

## **Context**

We are looking for a motivated **Frontend Developer Intern** to join our team at **Aitaca**.

The goal is to evaluate your **React fundamentals**, your ability to work with **component state**, and how you approach a small UI problem.

A **basic React project is already set up in this repository**, so you can focus entirely on the task.

⏱️ **Estimated time:** 30–60 minutes

---

## **General Instructions**

1. **Fork** this repository to your GitHub account.
2. Implement the tasks described below.
3. Commit your changes (at least **1–2 commits**).
4. Reply to the email where you received this test with a link to your forked repository.

---

## **Objective**

Your task is to build a small **Size Selector** feature using **React**.

The feature simulates a simplified e-commerce interaction where a user selects a product size.

---

## **Core Task**

### **Size Selector Component**

Create a React component called **`SizeSelector`**.

---

### **Data**

Use the following list of sizes:

```js
const sizes = ["XS", "S", "M", "L", "XL"];
```

---

### **UI Requirements**

- Display the sizes as **buttons**
- Show a title above the buttons:

```
Select your size
```

---

### **Selection Logic**

- Only **one size** can be selected at a time
- Clicking a size selects it
- Clicking another size updates the selection

---

### **State Message**

- When **no size** is selected, display:

```
Please select a size
```

- When a size **is selected**, display:

```
Selected size: M
```

(Replace `M` with the selected size.)

---

### **Disabled Size**

- The size **"XL" must be disabled**
- Disabled sizes:
  - Must not be clickable
  - Should look visually different (basic styling is enough)

---

## **Project Structure**

Please follow this structure:

```
src/
 ├─ components/
 │   └─ SizeSelector.jsx
 ├─ App.jsx
 └─ main.jsx
```

---

## **Technical Requirements**

✔ Use **React with functional components**  
✔ Use **`useState`** for state management  
✔ No external libraries (besides React)  
✔ Styling can be **basic CSS or inline styles**  
✔ JavaScript only (no TypeScript required)

---

## **Bonus Tasks (Optional)**

✔ Add a **“Clear selection”** button  
✔ Add a **hover effect** for enabled buttons  
✔ Show a message if the user tries to click the disabled size  

---

## **Evaluation Criteria**

✅ React Basics  
✅ Logic  
✅ Code Quality  
✅ UI Feedback  

---

## **Questions to Answer**

1️⃣ How long did you spend on the test?  
2️⃣ What part of the solution are you most proud of?  
3️⃣ If you had more time, what would you improve or add?

---

## **How to Get Started**

```bash
npm install
npm run dev
```

---

## **Good Luck!** 🚀
