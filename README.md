# Animated-Tab-Bar


We see tab bars every day.

They guide users inside the app, allowing them to quickly switch between different tabs. Apple provides a nice into in their Human Interface Guidelines:


https://animated-tab-bar-magamed.netlify.app/

Tab bars are translucent, may have a background tint, maintain the same height in all screen orientations, and are hidden when a keyboard is displayed. A tab bar may contain any number of tabs, but the number of visible tabs varies based on the device size and orientation. If some tabs can’t be displayed due to limited horizontal space, the final visible tab becomes a More tab, which reveals the additional tabs in a list on a separate screen

But who said mobile navigation should be boring?

Let’s explore interesting animations inside the tab bars. I focused first on the ones made for iOS platform. And mentioned several useful guides to implement animated tab bars in Swift 📚

Some of the animations are from real apps. While others — are just nice design concepts, made for inspiration.

Would you use some of them for your apps?

![gif](https://github.com/AndyMagwayer/Animated-Tab-Bar/blob/main/1_yTtJ9dHsouqXC4y3B3oO5g.gif)


Looking to make your internet site greater dynamic and engaging? Learn how to create an animated tab bar the usage of HTML, CSS, and JavaScript. In this guide, we will stroll you thru the advantages of an animated tab bar, the HTML and CSS structure, and how to add animations and transitions with JavaScript. Plus, we are going to share high-quality practices to make sure your tab bar is effortless to navigate and responsive on all devices.

![Task Bar image
](https://github.com/AndyMagwayer/Animated-Tab-Bar/blob/main/%D0%91%D0%B5%D0%B7%20%D0%BD%D0%B0%D0%B7%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F.png)

## Respect reduced motion without losing selection

[main.css](main.css) applies a 1.5-second `strok` animation to the active SVG, transitions the selected item's transform for 0.7 seconds, and transitions the page color and moving notch. There is no reduced-motion override. In a derivative, disable those animations and transitions under `prefers-reduced-motion: reduce`, but leave the active class and its final transforms intact. Change tabs with the preference enabled to verify the selection and notch are still visible. Original design credit remains in [index.js](index.js).
