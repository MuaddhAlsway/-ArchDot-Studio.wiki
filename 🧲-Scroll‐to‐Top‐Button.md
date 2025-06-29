```md
# 🎚 Scroll to Top Button

## 🎥 Functionality

Displays a "scroll-up" button when the user scrolls down the page beyond 350px.
```
---
### 🧹 js
```

window.addEventListener("scroll", () => {
  const scrollUp = document.getElementById("scroll-up");
  if (window.scrollY >= 350) {
    scrollUp.classList.add("show-scroll");
  } else {
    scrollUp.classList.remove("show-scroll");
  }
});
```
---
## 🪧 Description

   ▫️ Adds/removes the class show-scroll to toggle visibility

   ▫️ Improves user navigation experience