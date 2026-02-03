# Frontend Mentor - Tip calculator app solution

This is a solution to
the [Tip calculator app challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/tip-calculator-app-ugJNGu_0z).
Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
- [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the app depending on their device's screen size
- See hover states for all interactive elements on the page
- Calculate the correct tip and total cost of the bill per person
- See an error message when the number of people is set to zero
- Reset the app to its initial state

### Links

- Solution URL: [Tip Calculator repo](https://github.com/acheco/tip-calculator)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- [Vue.js](https://vuejs.org/) - JS library
- [Tailwind CSS](https://tailwindcss.com/) - For styles
- [Vite](https://vitejs.dev/) - Frontend Tooling

### What I learned

During this project, I deepened my knowledge of Vue 3 Composition API, specifically using `computed` properties for
real-time calculations and `v-model` for two-way data binding with custom components.

Example of a computed property used for tip calculation:

```javascript
const tipPerPerson = computed(() => {
    const billVal = parseFloat(bill.value) || 0;
    const peopleVal = parseInt(people.value) || 0;
    const tipVal = tip.value;

    if (peopleVal <= 0) return 0;

    const totalTip = (billVal * tipVal) / 100;
    return totalTip / peopleVal;
});
```

I also implemented validation for the number of people input to prevent division by zero.

## Project setup

### Install dependencies

```bash
npm install
```

### Compiles and hot-reloads for development

```bash
npm run dev
```

### Compiles and minifies for production

```bash
npm run build
```

## Author

- Frontend Mentor - [@acheco](https://www.frontendmentor.io/profile/acheco)