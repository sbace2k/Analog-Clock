# Analog Clock

A beautiful, real-time analog clock built with HTML, CSS, and JavaScript. This project displays the current time with smooth-rotating hour, minute, and second hands.

## Project Structure

### Files

- **ac.html** - Main HTML file containing the clock structure and numbering
- **ac.css** - Stylesheet for the clock's appearance and animations
- **ac.js** - JavaScript logic to update the clock hands in real-time

## Features

- **Real-time Display** - Updates every second to show the current time
- **Three Hands** - Hour (red), minute (blue), and second (white) hands
- **Clock Numbers** - Numbered 1-12 displayed around the clock face
- **Modern Design** - Glass-like effect with dark theme
- **Responsive Layout** - Centered on the page with full viewport height

## How It Works

### JavaScript Logic (`ac.js`)

The script calculates the rotation angles for each hand based on the current time:

- **Hour hand**: Rotates 30° per hour + 0.5° per minute
- **Minute hand**: Rotates 6° per minute
- **Second hand**: Rotates 6° per second

The `displayTime()` function is called every 1000ms (1 second) using `setInterval()` to update the clock continuously.

### Styling (`ac.css`)

- **Container**: Flexbox layout for centering
- **Clock Face**: 300px circular container with semi-transparent background
- **Clock Hands**: Positioned absolutely and rotated using CSS transforms
- **Center Dot**: Small white circle at the center where all hands meet

## Color Scheme

| Element | Color |
|---------|-------|
| Hour Hand | Red (#ff3d58) |
| Minute Hand | Blue (#00a6ff) |
| Second Hand | White (#ffffff) |
| Background | Dark Gray (#212121) |
| Clock Face | Semi-transparent White |
| Numbers | White |

## Usage

Simply open `ac.html` in a web browser. The clock will automatically display the current time and update in real-time.

## Installation

No installation required. This is a standalone project that works in any modern web browser.

## Browser Compatibility

Works with all modern browsers that support:
- CSS Flexbox
- CSS Transforms
- JavaScript ES6

## Future Enhancements

- Digital time display
- 12/24 hour format toggle
- Timezone selection
- Sound effects on the hour
