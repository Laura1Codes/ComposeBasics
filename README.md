# Compose Basics

A collection of small Android apps I built with **Kotlin** and **Jetpack Compose** while getting back into Android development.

## Task Manager

A simple screen that shows a completion icon and a confirmation message when all tasks are done. I used a `Column` to stack the image and text, and `Scaffold` padding to keep the content clear of the system bars.

<img width="280" alt="Task Manager screen showing all tasks completed" src="https://github.com/user-attachments/assets/f27b595e-b9a6-4c21-aadb-8bb5cd2a4113" />

## Compose Article

An article screen with a banner image, a title, and two paragraphs introducing Jetpack Compose. I practised loading text from Android string resources, adding spacing with `Modifier.padding`, and formatting paragraphs with `TextAlign.Justify`.

<img width="280" alt="Compose Article screen introducing Jetpack Compose" src="https://github.com/user-attachments/assets/bd612af2-ef26-448a-9434-49e0dbaa8131" />


## Compose Quadrant

A screen divided into four equal quadrants, each introducing a different Jetpack Compose layout or composable. I practised nesting `Row` and `Column` layouts, using `Modifier.weight()` to distribute space equally, and creating reusable composable functions to avoid code duplication.

<img width="280" alt="Compose Quadrant screen showing four equally sized sections" src="https://github.com/user-attachments/assets/bb72eb4c-9c01-4d27-8d8c-fb317b99a297" />

## Business Card

A personal business card displaying my name, job title, and contact details.

I practised creating reusable composables, importing custom Material Symbols, and understanding the difference between `ImageVector` icons and drawable resource IDs (`Int`), using `painterResource()` to load custom icons.

<img width="280" alt="Business Card app displaying my name, job title and contact details" src="https://github.com/user-attachments/assets/01e9d8f1-70f9-4c77-92e6-3d1a1a4fb6ca" />

### Understanding Modifier Flow

I initially struggled with understanding how modifiers are passed between composables, particularly the difference between extending an existing modifier and creating a new one. To reinforce my understanding, I used a visual diagram to map out the modifier flow throughout the app.

<img width="800" alt="Diagram explaining how modifiers are passed and applied throughout the Business Card app" src="https://github.com/user-attachments/assets/5e5a8567-91fd-4ba8-a37b-1eaef9a62ade" />
