# The CookBook - Premium Recipe Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node Version](https://img.shields.io/badge/node-%3E%3D16.0.0-green)](https://nodejs.org/)

A modernized, full-stack web application designed to elevate the culinary experience. The CookBook provides a centralized platform for recipe discovery and cataloging with a luxurious, aesthetics-first dark interface, glassmorphism principles, and an efficient Node.js backend.

---

## ✨ Key Features

- **Sleek Dark Aesthetic**: Fully immersive, dark-theme user interface developed with native CSS capabilities, ensuring high visual appeal and accessibility.
- **Glassmorphism & Micro-Animations**: Modern design components including translucent sticky navigation, interactive card transitions, and depth-driven lighting.
- **User Authentication**: Full lifecycle authentication system (Sign Up/Login) backed by securely integrated MongoDB schemas.
- **Interactive Recipe Vault**: A filterable database of culinary blueprints, featuring an intelligent overlay modal view to showcase detailed preparation methodologies without disrupting page flow.
- **Secure Static Routing**: Implementation of isolated production standards where sensitive backend controller files are separated from clean UI exposure.

---

## 🛠️ Tech Stack

- **Core & Logic**: JavaScript (ES6+)
- **Frontend Render**: HTML5, CSS3 Grid/Flexbox system (Vanilla architecture)
- **Styling Philosophy**: Modern Typography (Outfit/Inter), Glass-blur, Layered Box-shadows.
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database Layer**: MongoDB via Mongoose ODM
- **Security**: BcryptJS (Password hashing and salt generation)
- **Dependency Injection**: Dotenv (Environment variable handling)

---

## 📂 Project Directory Map

```text
cookbook/
├── public/                # Webroot for static assets 
│   ├── css/               # Aesthetic stylesheets
│   │   └── styles.css     # Central style intelligence
│   ├── index.html         # Entry/Sign Up
│   ├── login.html         # Secure gate
│   ├── home.html          # Dashboard hub
│   ├── allrecipes.html    # Catalog matrix
│   ├── aboutus.html       # Narrative container
│   └── contact.html       # Support route
├── server.js              # Core Application controller
├── .env.example           # Secure blueprint
├── .gitignore             # Version exclusion maps
└── package.json           # Manifest & configurations
```

---

## 🚀 Getting Started

Follow these prompt steps to mount and spin up the platform locally.

### 1. Prerequisite Check
Ensure that you have **Node.js** installed on your development node and a local or cloud instance of **MongoDB** currently operational.

### 2. Setup Environment
Clone the codebase and perform standard package derivation:
```bash
# Clone into local environment
git clone https://github.com/Rishikesh324/cook-book.git

# Transition into directory
cd cookbook

# Execute dependency retrieval
npm install
```

### 3. Finalize Configuration
Generate the environment definition from the provided framework template:
```bash
cp .env.example .env
```
Edit `.env` to reflect your definitive `MONGODB_URI` mapping and operational `PORT`.

### 4. Launch Operational Grid
Execute in live production trigger:
```bash
npm start
```
The application is configured default to mount on `http://localhost:3000`.

---

## 📜 License
Distribution distributed under standard MIT License architectures. View LICENSE for specific declarations.
