# 🫧 Bubble Festival — A Pure CSS Game

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-0%20lines-brightgreen)

An interactive mini-game and animated story built entirely
with HTML and CSS. No JavaScript, no images, no game engine -
just CSS, imagination and a slightly evil cat.

**[🎮 Play the Game](https://bubble-festival-css-game.netlify.app/) · [📝 Read the Development Story](https://medium.com/@arisusaktos/a-story-of-bubble-festival-pure-css-game-cbf4e373cf60)**

Originally created in January 2018 as a creative coding experiment.

## 🐈 The Story

Every year, cats from across the universe gather in the village of Saktos to celebrate the Bubble Festival.

But this year, their peaceful celebration is interrupted by Purr Evil, a mischievous cat who turns the bright, happy day into a spooky night.

Plot twist: YOU are Purr Evil!

Your mission is to destroy as many bubbles as possible before Purretta Goodie arrives to save the festival.

## About the Project

Bubble Festival was created to explore how far CSS can be pushed beyond traditional website styling.
I wanted to challenge myself to build not only a playable game, but also an animated visual story, using nothing but HTML elements and CSS properties.

The result combines creative coding, illustration, animation, storytelling and interactive game mechanics.

## Features

- Interactive bubble-popping gameplay
- CSS-only scoring system
- Animated day and night environments
- Original characters drawn entirely with CSS
- Sequential animated storytelling
- Comic-style battle scene
- No JavaScript or image assets
- No installation or build process required

## How Does It Work?

### Game mechanics without JavaScript

Each interactive bubble consists of a checkbox and a styled label.

Clicking the bubble changes the checkbox state. The CSS `:checked` pseudo-class is then used to hide the bubble and update the score.

### CSS-based scoring system

The score is managed using CSS counters rather than JavaScript variables.
```css
body {
    counter-reset: bubble-points;
}

input:checked {
    counter-increment: bubble-points;
}

.mypoints::before {
    content: counter(bubble-points);
}

.bubble input:checked + label {
    display: none;
}
```

### Animation and storytelling

Each scene was developed separately and later combined into a continuous animated story using CSS keyframes and animation delays.

### Pure CSS illustrations

All characters and surroundings were created by combining simple geometric shapes using:
- Border radius
- CSS borders and triangles
- Gradients
- Transforms
- Absolute positioning
- Pseudo-elements
- Layering and z-index

The same basic character shapes were adapted to create different characters and expressions.

## Development Process

Before writing the code, I sketched the characters and scenes on paper to break complex illustrations into simpler geometric shapes.

The project was then divided into individual scenes, making it easier to develop, test and refine each animation independently.

Reusable visual elements were adapted across multiple scenes, particularly the characters and the day and night landscapes.

<img width="717" height="579" alt="purr-evil" src="https://github.com/user-attachments/assets/606affb6-f526-40dd-b165-1e6fcbb47d98" />

<img width="670" height="295" alt="purr-evil2" src="https://github.com/user-attachments/assets/d8792969-718d-4831-a1c8-c3a150aad88b" />

## Known Limitations

This project was originally developed in 2018 as a desktop-focused CSS experiment.

- Firefox exhibited occasional checkbox interaction and score-reset issues during original testing.
- The game was not designed for mobile devices.
- Current browser compatibility has not been retested.


## Further Reading

I documented the creative process, technical challenges, CSS techniques and lessons learned in my Medium article:
[A story of 'Bubble Festival' - pure CSS game](https://medium.com/@arisusaktos/a-story-of-bubble-festival-pure-css-game-cbf4e373cf60)

## Author
Created by [Alicja (Arisu)](https://github.com/arisaktos)

Made for the love of CSS. ❤️
