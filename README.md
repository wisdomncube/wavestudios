# Wave Studios Website

This is the single-page website for **Wave Studios**, a professional media production company.

## Overview

The website is built as a single `index.html` file, containing all the necessary HTML, CSS, and JavaScript. It features a modern, responsive design inspired by the provided reference, with a focus on visual storytelling.

## Features

*   **Single-Page Design:** All content is easily accessible on one page.
*   **Responsive Layout:** Looks great on desktops, tablets, and mobile devices.
*   **Dynamic Elements:** Smooth scrolling, sticky navigation, and scroll-triggered animations.
*   **Sections Included:**
    *   Home (Hero)
    *   About Us
    *   Our Services
    *   Portfolio
    *   Clients & Testimonials
    *   Packages
    *   Blog / Insights
    *   Contact Us

## Customization Instructions

### Replacing Placeholder Images

Since I could not directly access the files in your Google Drive without authentication, I have used high-quality placeholder images from Unsplash that match the theme of your sections.

**To replace these with your own images:**

1.  **Download your images:** Go to your [Google Drive Folder](https://drive.google.com/drive/folders/1ZWcKBTxDJL0WiyI5zRdlsfrDJVgOIFqk?usp=sharing) and download the images you want to use.
2.  **Organize:** Create a folder named `images` in the same directory as this `index.html` file and place your downloaded images there.
3.  **Update `index.html`:**
    *   Open `index.html` in a text editor (like Notepad, TextEdit, or VS Code).
    *   Search for the `<img>` tags or `background-image` styles.
    *   Replace the `src` URL (e.g., `https://images.unsplash.com/...`) with the path to your local image (e.g., `images/my-photo.jpg`).

    **Example:**
    
    *Change this:*
    ```html
    <img src="https://images.unsplash.com/photo-1542038784456-1ea6350566bd..." alt="Photography">
    ```
    
    *To this:*
    ```html
    <img src="images/photography-service.jpg" alt="Photography">
    ```

### Updating Contact Information

Scroll down to the **Contact Us** section in the code (around line 850) and update the placeholders with your actual details:
*   Phone Number: `+27 XXX XXX XXXX` -> `+27 123 456 7890`
*   Address: `[Insert Address]` -> `123 Wave Street, Cape Town`
*   Social Media Links: Update the `#` in the footer with your actual profile URLs.

## Usage

Simply double-click the `index.html` file to open it in your web browser. No server setup is required.
