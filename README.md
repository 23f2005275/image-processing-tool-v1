# Image Grayscale Filter & Theme Web App
A simple, responsive single-page web application built with HTML and Tailwind CSS that allows users to apply a grayscale filter to an image and toggle between light and dark themes. Users can either use a default image or provide a URL to their own image.

## Table of Contents
- [Features](#features)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Usage](#usage)
- [Project Structure](#project-structure)
- [License](#license)

## Features
-   Displays a default image (`sample.png`).
-   Allows users to input an image URL to display a custom image.
-   Button to apply or remove a grayscale filter to the displayed image.
-   **Theme Toggling:** Switch between a light and dark theme with a single button click. The chosen theme is persisted in your browser's local storage.
-   Responsive design using Tailwind CSS.

## Getting Started

### Prerequisites
You only need a web browser to run this application. No special server setup is required.

### Installation
1.  **Clone the repository (or download the files):**
    ```bash
    git clone <repository-url>
    cd image-grayscale-app
    ```
    (If this is a generated file, just save `index.html`, `README.md`, `LICENSE`, and `sample.png` in the same directory.)

2.  Ensure that `index.html`, `README.md`, `LICENSE`, and `sample.png` are all in the same directory.

### Usage
1.  **Open `index.html`:** Simply open the `index.html` file in your preferred web browser.
    ```bash
    # Example command (on macOS)
    open index.html
    ```
    Or navigate to the file in your file explorer and double-click it.

2.  **View Default Image:** The app will load with `sample.png` displayed by default.

3.  **Apply/Remove Filter:** Click the "Apply Grayscale Filter" button to toggle the grayscale effect on the image. The button text will change accordingly.

4.  **Load Custom Image:** Enter an image URL into the "Image URL" input field and press Enter or click outside the input. The displayed image will update. If the input is cleared, it will revert to `sample.png`. The grayscale filter will be reset when a new image is loaded.

5.  **Change Theme:** Click the "Change Theme" button to toggle between the light and dark visual themes. Your preference will be saved and applied on subsequent visits.

## Project Structure
```
.
├── index.html       # The main web application file.
├── README.md        # This readme file.
├── LICENSE          # The MIT License for the project.
└── sample.png       # The default image used by the application.
```

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
