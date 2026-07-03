# ✏️ pencilLamp3D - Multi-Color Pencil Lamp

Welcome to the **pencilLamp3D** repository! This project contains the 3D CAD models for a creative, modular lamp designed to resemble a classic wooden pencil. 

## 📂 Project Overview
This repository hosts the digital design for a novelty/functional desk lamp. The design is intentionally separated into multiple geometric components (the yellow body, the black graphite tip/accents, and the blank/eraser end) to allow for **multi-color 3D printing** or modular post-processing. 

## 🗂️ Repository Contents
The repository includes the native modeling file, separated manufacturing files, and a visual reference.

### Native Rhino File (`.3dm`)
*   **`Pencil.3dm`**: The master Rhinoceros 3D project file. This contains the complete, assembled NURBS geometry, allowing you to easily modify the proportions, scale, or design details of the pencil lamp.

### 3D Printing Files (`.stl`)
The lamp is broken down into distinct mesh files, making it ideal for multi-material 3D printing systems (like Bambu Lab AMS or Prusa MMU) or for printing in parts and gluing them together.
*   **`YellowPencil.stl`**: The main hexagonal body of the pencil.
*   **`Black.stl`**: The dark components (likely the "graphite" writing tip or ferrule accents).
*   **`Blank.stl`**: The light-colored components (likely the eraser or metal band details).

### Visual Reference
*   **`example.jpg`**: A rendered preview or photograph of the final assembled pencil lamp.

## 🛠️ Tools & Technologies
*   **Software:** [Rhinoceros 3D (Rhino)](https://www.rhino3d.com/) - Used to model the precise hexagonal geometry and mechanical clearances of the pencil design.
*   **File Formats:** `.3dm` (Rhino's native format) and `.stl` (Standard Tessellation Language, the universal format for 3D printing).

## 🖨️ Manufacturing & 3D Printing
This model is optimized for FDM or Resin 3D printing. 
1.  **Multi-Color Printing:** If you have a multi-material printer, load `YellowPencil.stl`, `Black.stl`, and `Blank.stl` into your slicer (Bambu Studio, PrusaSlicer) and assign the respective filament colors (Yellow, Black, and White/Pink).
2.  **Single-Color/Modular Printing:** If you are printing on a standard single-extruder printer, print the three STL files separately and use a strong adhesive (like CA glue/Superglue or epoxy) to assemble the pencil components.
3.  **Orientation:** Print the main body vertically or at a slight angle to maximize the strength of the hexagonal walls.

## 👤 Author
*   **Anastasia Repina** 
*   Check out my other 3D CAD projects and my CV at [arepina.github.io](https://arepina.github.io/)

---
*Feel free to download the files, print your own pencil lamp, or modify the design in Rhino to create your own stationery-inspired lighting!*
