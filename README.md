# ⚡ Mundo Bruxo: Hogwarts Interactive Hub (Vanilla JS SPA)

<div align="center">

![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-Semantic-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Modern-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Clean-4CAF50?style=for-the-badge)
![SPA](https://img.shields.io/badge/Application-SPA-purple?style=for-the-badge)

### 🌐 Live Demo

[Open Hogwarts Interactive Hub](https://devyurivieira.github.io/Hogwarts-Interactive-Hub/)

### An immersive Wizarding World experience built with pure Vanilla JavaScript.

</div>

---

# 🇺🇸 English Version

# 📋 Table of Contents

- [Overview](#-overview)
- [Core Features](#-core-features)
- [Architecture](#-architecture)
- [Performance Highlights](#-performance-highlights)
- [Folder Structure](#-folder-structure)
- [Technology Stack](#-technology-stack)
- [Getting Started](#-getting-started)
- [Developer](#-developer)

---

# 🎯 Overview

**Mundo Bruxo: Hogwarts Interactive Hub** is an immersive Single Page Application (SPA) inspired by the Wizarding World universe.

Built entirely with:

- Vanilla JavaScript
- HTML5
- CSS3

The project focuses on:

- Advanced DOM manipulation
- Modular architecture
- Dynamic rendering
- Smooth UI/UX animations
- Browser-native performance optimization

Without relying on frameworks such as React or Vue.

The goal is to demonstrate strong frontend engineering fundamentals through clean architecture, component modularization, and native browser APIs.

---

# ✨ Core Features

## 🧙 Sorting Ceremony

- Interactive Sorting Hat sequence
- Typewriter animation effect
- Dynamic house assignment
- UI interaction lock during ceremony

---

## 🗺️ Marauder's Map Experience

- Interactive foldable map
- Animated footsteps using trigonometric calculations
- SPA navigation system
- Dynamic visual transitions

---

## 📚 Dynamic Content Rendering

- Movies catalog
- Books catalog
- Fantastic Beasts section
- Series tracking
- Spell grimoire system

All sections are rendered dynamically through modular JavaScript components.

---

## 🌗 Lumos / Nox Mode

- Global theme toggling
- Keyboard-triggered interactions
- Dynamic CSS variable updates

---

# 🧠 Architecture

## 📦 Modular Frontend Structure

The application follows a clean modular architecture:

- `components/` → reusable UI logic
- `pages/` → page rendering logic
- `data/` → application datasets
- `utils/` → helper functions and persistence
- `router.js` → SPA navigation system

---

## ⚡ Dynamic Rendering Engine

The UI is generated dynamically using JavaScript modules instead of static hardcoded HTML.

The architecture emphasizes:

- Separation of Concerns
- Reusable Components
- Maintainable State Flow
- Scalable Folder Organization

---

## 🗂️ State Persistence

User preferences and house selection are persisted through:

- `localStorage`
- centralized app state management

Allowing SPA behavior without backend dependencies.

---

# 📊 Performance Highlights

## ⚡ Intersection Observer API

Lazy-loaded animations ensure effects are only rendered when visible on screen, improving rendering performance.

---

## 🚀 CSS Variable Theming

The entire interface updates dynamically through CSS Custom Properties (`:root`) based on the selected Hogwarts house.

---

## 📱 Fluid Responsiveness

Responsive typography implemented using:

```css
clamp()
```

Ensuring smooth scaling from mobile devices to large displays.

---

## 🎯 Native Browser Performance

Complex UI interactions are implemented using:

- Flexbox
- CSS Grid
- CSS transitions
- Native browser APIs

Avoiding framework overhead.

---

# 🏗 Folder Structure

```text
Hogwarts-Interactive-Hub
├── css/
│   ├── animations.css
│   ├── base.css
│   ├── components.css
│   ├── daily-prophet.css
│   ├── sorting-ceremony.css
│   └── variables.css
├── house/
│   └── (house crest images)
├── images/
│   └── (posters and general assets)
├── js/
│   ├── components/
│   │   ├── card-grid.js
│   │   ├── carousel.js
│   │   ├── navbar.js
│   │   ├── particles.js
│   │   └── sorting-ceremony.js
│   ├── data/
│   │   ├── books-data.js
│   │   ├── fantastic-beasts-data.js
│   │   ├── houses-data.js
│   │   ├── movies-data.js
│   │   ├── quotes-data.js
│   │   └── series-data.js
│   ├── pages/
│   │   ├── books.js
│   │   ├── fantastic-beasts.js
│   │   ├── home.js
│   │   ├── movies.js
│   │   └── series.js
│   ├── utils/
│   │   ├── dom.js
│   │   └── storage.js
│   ├── app.js
│   └── router.js
├── index.html
├── series.html
├── download.js
└── wiki-scraper.js
```

---

# ⚙️ Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Structure | HTML5 | Semantic layout |
| Styling | CSS3 | Animations, Grid, Flexbox |
| Logic | Vanilla JavaScript | Rendering and state |
| Storage | LocalStorage API | Persistence |
| Architecture | ES6 Modules | Modular organization |

---

# 🚀 Getting Started

## 📥 Clone Repository

```bash
git clone https://github.com/DevYuriVieira/Hogwarts-Interactive-Hub.git
```

```bash
cd Hogwarts-Interactive-Hub
```

---

## ▶️ Run Project

Since the project has zero backend or build-tool dependencies, simply:

- Open `index.html`
- Or use VS Code Live Server

---

# 🌐 Preview

```bash
Open index.html in your browser
```

---

# 👨‍💻 Developer

Developed by Yuri Vieira.

Focused on advanced frontend architecture using pure browser technologies without external frameworks.

---

---

# 🇧🇷 Versão em Português

# 📋 Índice

- [Visão Geral](#-visão-geral)
- [Funcionalidades](#-funcionalidades)
- [Arquitetura](#-arquitetura)
- [Destaques de Performance](#-destaques-de-performance)
- [Estrutura de Pastas](#-estrutura-de-pastas)
- [Stack Tecnológica](#-stack-tecnológica)
- [Como Executar](#-como-executar)
- [Desenvolvedor](#-desenvolvedor)

---

# 🎯 Visão Geral

**Mundo Bruxo: Hogwarts Interactive Hub** é uma experiência imersiva inspirada no universo Wizarding World construída inteiramente com:

- Vanilla JavaScript
- HTML5
- CSS3

O projeto foi desenvolvido com foco em:

- Manipulação avançada do DOM
- Arquitetura modular
- Renderização dinâmica
- Animações fluidas
- Performance nativa do navegador

Sem utilizar frameworks como React ou Vue.

O objetivo é demonstrar domínio sólido de engenharia frontend através de arquitetura limpa e organização escalável.

---

# ✨ Funcionalidades

## 🧙 Cerimônia do Chapéu Seletor

- Sequência interativa
- Efeito typewriter
- Seleção dinâmica de casas
- Bloqueio temporário da interface

---

## 🗺️ Mapa do Maroto

- Mapa interativo dobrável
- Pegadas animadas usando trigonometria
- Navegação SPA
- Transições dinâmicas

---

## 📚 Renderização Dinâmica

- Catálogo de filmes
- Livros
- Fantastic Beasts
- Séries
- Grimório de feitiços

Todo o conteúdo é renderizado dinamicamente através de componentes JavaScript.

---

## 🌗 Sistema Lumos / Nox

- Alternância global de temas
- Atalhos de teclado
- Atualização dinâmica de variáveis CSS

---

# 🧠 Arquitetura

## 📦 Estrutura Modular

A aplicação segue uma arquitetura modular baseada em:

- `components/`
- `pages/`
- `data/`
- `utils/`
- `router.js`

---

## ⚡ Motor de Renderização

A interface é construída dinamicamente utilizando JavaScript modular em vez de HTML estático.

A arquitetura prioriza:

- Separação de responsabilidades
- Componentização
- Escalabilidade
- Organização limpa

---

## 🗂️ Persistência de Estado

As preferências do usuário e a casa selecionada são persistidas via:

- `localStorage`
- gerenciamento centralizado de estado

---

# 📊 Destaques de Performance

## ⚡ Intersection Observer API

As animações são carregadas apenas quando entram na viewport, reduzindo processamento desnecessário.

---

## 🚀 Tematização via CSS Variables

A interface muda dinamicamente através de variáveis CSS (`:root`) com base na casa escolhida.

---

## 📱 Responsividade Fluida

Uso de:

```css
clamp()
```

Para escalabilidade fluida entre dispositivos móveis e monitores grandes.

---

## 🎯 Performance Nativa

Uso intensivo de:

- Flexbox
- CSS Grid
- Transições CSS
- APIs nativas do navegador

Sem overhead de frameworks.

---

# 🏗 Estrutura de Pastas

```text
Hogwarts-Interactive-Hub
├── css/
├── house/
├── images/
├── js/
│   ├── components/
│   ├── data/
│   ├── pages/
│   ├── utils/
│   ├── app.js
│   └── router.js
├── index.html
├── series.html
├── download.js
└── wiki-scraper.js
```

---

# ⚙️ Stack Tecnológica

| Camada | Tecnologia | Objetivo |
|---|---|---|
| Estrutura | HTML5 | Semântica |
| Estilo | CSS3 | Layout e animações |
| Lógica | Vanilla JS | Estado e renderização |
| Persistência | LocalStorage | Cache e preferências |
| Arquitetura | ES6 Modules | Modularização |

---

# 🚀 Como Executar

## 📥 Clone o Repositório

```bash
git clone https://github.com/DevYuriVieira/Hogwarts-Interactive-Hub.git
```

```bash
cd Hogwarts-Interactive-Hub
```

---

## ▶️ Execute o Projeto

Abra:

```bash
index.html
```

Ou utilize o VS Code Live Server.

---

# 👨‍💻 Desenvolvedor

Desenvolvido por Yuri Vieira.

Projeto focado em arquitetura frontend avançada utilizando apenas tecnologias nativas do navegador.
