# 🖼️ Graphic Profile

**Machine Learning Thrive Project** applies the same custom color chart as the graphic profile of _Johannes Gutenberg University_ to showcase that the project is connected to the university.

<br>

## 💠 Logo

### Company logo
The company logo is available in two versions: with the company name and slogan, and as a standalone icon/mark.

* **Logo with company name:**
  ![Logo with name and slogan](images/MLThrive_Logo_with_company_name.svg)
* **Logo with company name & slogan:**
  ![Logo with name and slogan](images/MLThrive_Logo_with_slogan.svg)
* **Logo mark (without text):**
  ![Logo mark](images/MLThrive_Logo_mark.svg)

**Logo Font:** `Outfit`

<br>

### University logo

![Johannes Gutenberg University logo](images/logoHigh.svg)

<br>

## 🔤 Font

`font-family: Noto Sans, serif;`

Noto Sans is chosen to follow the university's profile.
Next.js automatically self-hosts any Google Font.

<br>

## 🎨 Color Palette

This section outlines the project's color palette, including brand colors and utility/UI-specific colors. All colors are defined using `oklch` for perceptual uniformity and are mapped to custom CSS variables in the Tailwind config for easy reuse.

<br>

### 🔷 Brand Colors

These are the primary colors that represent the brand identity.

| Color Name | Color | HEX | oklch | Tailwind Config |
| :--- | :--- | :--- | :--- | :--- |
| **Primary** | Dark Red | `#961626` | `oklch(0.415 0.163 20.6)` | `--color-primary` |
| **Secondary** | Dark Gray | `#636363` | `oklch(0.5 0 0)` | `--color-secondary` |
| **Tertiary** | Light Gray | `#ECECEC` | `oklch(0.94 0 0)` | `--color-tertiary` |
| **Quaternary** | White | `#FFFFFF` | `oklch(1 0 0)` | `--color-quaternary` |
| **Quinary** | Black | `#000000` | `oklch(0 0 0)` | `--color-quinary` |
| **Senary** | Dark Blue | `#1A2935` | `oklch(0.273 0.032 243.4)` | `--color-senary` |

<br>

### 🛠️ Utility / UI Colors

These colors support the design system by defining text, background, and interaction states. They're mostly used for layout elements, contrast, and readability.

| Use Case | Class Names | Tailwind Config |
| :--- | :--- | :--- |
| **Main Text Color (Dark Gray)** | `text-main-text` | `--color-main-text: oklch(0.5 0 0);` |
| **Primary Background (White)** | `bg-quaternary` | `--color-quaternary: oklch(1 0 0);` |
| **Secondary Background (Light Gray)** | `bg-underlay` | `--color-underlay: oklch(0.94 0 0);` |
| **White on Dark Red Background** | `text-accent-text bg-accent-underlay` | `--color-accent-underlay: oklch(0.415 0.163 20.6);`, `--color-accent-text: oklch(1 0 0);` |
| **White on Dark Gray Background** | `text-card-text bg-card-underlay` | `--color-card-underlay: oklch(0.5 0 0);`, `--color-card-text: oklch(1 0 0);` |
| **White on Dark Blue Background** | `text-white bg-senary` | `--color-senary: oklch(0.273 0.032 243.4);` |
