# 🕰️ Digital Clock

A clean, responsive, real-time digital clock web application built with **HTML5**, **CSS3**, and **Vanilla JavaScript**.

## ✨ Features

* **Real-Time Tracking:** Dynamically updates every second to display the current hours, minutes, and seconds.
* **12-Hour Format with AM/PM:** Displays time in a 12-hour format along with an AM/PM indicator.
* **Leading Zeros:** Automatically adds leading zeros to single-digit minutes and seconds for a consistent look.
* **Immersive Design:** Features a centered digital interface with bold monospace typography, a backdrop blur effect, and a scenic background wallpaper (`wallpaper.jpeg`).

## 📁 Project Structure

```plaintext
├── index.html        # Main structure of the digital clock
├── style.css         # Styling, layout, and visual effects
├── script.js         # Clock logic and real-time updates
└── wallpaper.jpeg    # Background image asset
```

## 🚀 Getting Started

No build tools or package installations are required.

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/digital-clock.git
```

### 2. Navigate to the Project Directory

```bash
cd digital-clock
```

### 3. Run the Project

Ensure the following files are present in the same directory:

* `index.html`
* `style.css`
* `script.js`
* `wallpaper.jpeg`

Open `index.html` in any modern web browser to view the application.

## 🛠️ How It Works

### Date Object

The `updateClock()` function retrieves the current local time using JavaScript's built-in `Date` object.

### Formatting

* Converts 24-hour time into a 12-hour format.
* Determines whether the current period is **AM** or **PM**.
* Adds leading zeros where necessary to maintain a uniform display.

### Interval Updates

The application uses `setInterval()` to call `updateClock()` every `1000` milliseconds (1 second), ensuring the displayed time remains accurate and up to date.

```javascript
setInterval(updateClock, 1000);
```

## 📸 Preview

Add a screenshot of your project here:

```markdown
![Digital Clock Screenshot](Screenshot 2026-07-25 124207.png
)
```

## 💻 Technologies Used

* HTML5
* CSS3
* JavaScript (ES6)

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository, create a feature branch, and submit a pull request.

## 📜 License

This project is licensed under the MIT License. Feel free to use, modify, and distribute it for personal and commercial purposes.

---

Made with ❤️ using HTML, CSS, and JavaScript.
