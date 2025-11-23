# 🎂 Happy Birthday Beautiful! 🎉

A personalized, mobile-optimized, and animated single-page birthday wish website designed to celebrate a special person.

## ✨ Features

* **Responsive & Mobile-First Design:** Optimized specifically for smaller screens like the Galaxy A06 (based on CSS media queries in the code).
* **Animated Background:** Includes subtle floating hearts and twinkling stars for a magical atmosphere.
* **Dynamic Photo Gallery:** A grid layout to display precious memories, featuring hover effects.
* **Interactive Wishes:** A button to generate random, personalized birthday messages with a celebration animation.
* **Music Controls:** An integrated audio player with play/pause functionality and a volume slider, with a specific song title mentioned (`Wahi Bindu Watena...`).
* **Celebration Mode:** A dedicated button that triggers bursts of floating hearts, sparkles, and a screen pulse, and automatically plays music and generates a wish.

## 🚀 Getting Started

To deploy this website, follow these simple steps.

### Prerequisites

You only need a modern web browser to view the final product.

### Installation & Setup

1.  **Clone or Download:** Download the `index.html` file and the necessary assets into a new project folder (e.g., `birthday-project`).

2.  **Create Asset Folders:** Inside your project folder, create the following directories to match the paths in the HTML file:
    * `images/` (For the photos)
    * `audio/` (For the background music)

3.  **Add Assets:**
    * **Photos:** Place your 8 photos in the `images/` folder and name them according to the `index.html` file (e.g., `2.jpg`, `13.jpg`, `10.jpg`, etc. up to `15.jpg` and `8.jpg`).
    * **Music:** Place your desired background music file in the `audio/` folder and name it **`1.mp3`**.

    > **Note:** The current HTML expects the music file path to be `audio/1.mp3`. Make sure your file name matches this, or update the `<source src="audio/1.mp3" ...>` tag.

4.  **Open in Browser:** Open the `index.html` file in any web browser to view the local version of the website.

## 🛠️ Customization

You can easily customize various aspects of the page:

### 1. Title and Subtitle

Edit the text within the `<h1>` and `<p>` tags inside the `<header>`:

```html
<h1 class="title">Happy Birthday Baby Doll 🎉</h1>
<p class="subtitle">Celebrating the most amazing person in my life</p>
