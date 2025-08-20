# 🖱️ Point Mouse Display

A simple React application that demonstrates how to track and display the mouse position using the **render props pattern**.

## 🚀 Features
- Tracks the current mouse position on the screen.
- Displays the mouse coordinates in two formats:
  - **Panel View**: X and Y coordinates shown side by side.
  - **Point View**: Coordinates displayed as `(x, y)`.
- Uses **React hooks** (`useState`, `useEffect`) and a **render prop** component for reusable logic.

## 📂 Project Structure
```
src/
 ├── App.js        # Main app component
 ├── App.css       # Styles
 └── index.js      # Entry point
```

## 🛠️ Installation & Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/point-mouse-display.git
   cd point-mouse-display
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

4. Open your browser at:
   ```
   http://localhost:3000
   ```

## 💡 Usage
Move your mouse around the screen and watch the coordinates update in real time.

Example:
```
x: 320   y: 240
(320, 240)
```

## 📖 Concepts Covered
- React **functional components**
- **Hooks**: `useState`, `useEffect`
- **Render Props** pattern
- Event handling (`mousemove`)

## 🖼️ Preview
(Add a screenshot or gif of your app here if you want!)

## 📜 License
This project is open source and available under the [MIT License](LICENSE).

