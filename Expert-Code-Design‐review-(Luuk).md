# Expert Code/Design Review

## Introduction

***

## Preparation Questions

### Design & UX

* Are the header links necessary, considering they are also available in the hamburger menu?
* Is the visual hierarchy clear and easy to understand for first-time users?
* Does the layout work well across different screen sizes and devices?
* Are there any usability issues or confusing interactions you noticed?
* Does the design match the intended brand or theme of the project?

Design: https://www.figma.com/design/KyotJ9paNnRjecNhTAiXqC/Bijlmer-Chronicles-Project?node-id=13-2&t=6Uphv5Q5EKuRbSby-1

### Accessibility

* Are there any accessibility issues (e.g. contrast, keyboard navigation, screen reader support)?
* Is the semantic HTML structure appropriate?
Are ARIA attributes used correctly where needed and if needed? Like in the [hamburger menu component.](https://github.com/fdnd-agency/bijlmerchronicles/blob/dev/src/lib/components/molecules/HamburgerMenu.svelte)

### Code Quality and map structure

* How would you resolve the title described in issue [#138](https://github.com/fdnd-agency/bijlmerchronicles/issues/138)?
* Is the project’s file and folder structure clear and logical?
* Are there parts of the code that could be simplified or refactored?
* Do you see any performance issues or unnecessary complexity?

### Content & Functionality

* Is the content clear and understandable?
* Does the website communicate its purpose effectively?
* Are there any missing features or improvements you would recommend?

### Overall Feedback

* What is the biggest strength of this project?
* What would you prioritize improving first if this were your project?
* Is there anything that stands out as a potential problem in the long term?

## During code Review

Since it is quite a big question list, I (Luuk) asked different questions depending on the expertise of the reviewer. Some questions were answered, some were not.

### Adrian Holovaty

During his first test and scroll trough of the site, he noticed that the searchbar isn't currently working, and some pages weren't worked out yet. There were no <a> tags on the images yet and the map of the bottom of the site, wasn't linked yet too. I showed my hamburger-menu asking him for a review and code refactor if he taught it was needed, and he noticed my animation first. He talked about the fact that, "while the animation itself is great, the problem isn't that it's great, it's that the animation is finished while the other pages aren't". Sadly we didn't have the time to go about the refactor itself, but I learned a lot from talking with him. These are some other questions that were answered:

* How would you resolve the title described in issue [#138](https://github.com/fdnd-agency/bijlmerchronicles/issues/138)?

Answer: There is a css truncate way, he showed me [this](https://css-tricks.com/snippets/css/truncate-string-with-ellipsis/) article. I didn't know that this was possible in css too, and because of that, I never searched it up so it was great of him showing me there was a CSS way too.

* Is there anything that stands out as a potential problem in the long term? / Is the project’s file and folder structure clear and logical?

Answer: "Future you or other people who will work on this will need to learn the whole map structure and component structure. And while it is great for the work environment and school this will always be hard to step into. Always find a way to first build everything in CSS and HTML and if it is absolutely needed, then use javascript. It feels like that most stuff was built with javascript first which is the wrong mindset (I think personally)"