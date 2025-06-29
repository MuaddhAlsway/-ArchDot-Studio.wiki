
---


# 🌀 Infinite Scroll Loop

## 🛠 Description

▫️Duplicates the inner HTML content of a container to create an infinite scroll effect.

## 🧹 js
``` 
const container = document.getElementById('scrollContent');
container.innerHTML += container.innerHTML;
```
---
## Use Case

   ▫️ Used for horizontally or vertically scrolling elements where repeating content is desired.