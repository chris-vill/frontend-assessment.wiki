```
src/
  assets/
  components/
  core/
  hooks/
  pages/
  styles/
    abstracts/
    base/
    utilities/
```

### assets/

This contains images, videos, data and other resources

### components/

All of our components are in here. Small reusable components like buttons, icons, cards, headers, etc. Each component has its own folder and inside each folder is the JS file for the component and SASS Module file for scoped styling.

### core/

This is like a folder for miscellaneous, containing JS files for helper function, constants and more.

### hooks/

This contains our custom hooks that we can use anywhere.

### pages/

This contains the views like homepage, login, settings view, profile view, etc.. In this case it contains the `Main`, `Exercise1` and `Exercise2` views.

### styles/

This contains our SASS files for styling and inside here are a couple of subdirectories for better file organization. This is a variation of the [7-1 Pattern](https://sass-guidelin.es/#the-7-1-pattern) in SASS Guidelines.

### styles/abstracts/

This contains our SASS variables like colors, fonts and breakpoints.

### styles/base/

SASS files in here are for base styling, like how we want the whole app to be positioned in the HTML Document, general font family to be used everywhere, etc.

### styles/utilities/

Our mixins for shortcuts live here. I know you've mentioned to avoid abbreviations, let me explain. These mixins are inspired by [Atomic CSS](https://github.com/nemophrost/atomic-css) and [Tailwind CSS](https://tailwindcss.com/docs), but instead of utility classes we're using mixins that injects CSS props and values to style rules so that we can still use BEM methodology. In terms of varying interpretation, in this case there is very little room for interpretation if not none since the mixin's name is based on CSS properties like `m` for `margin` and `p` for `padding` (also, I didn't used all of my mixins in my boilerplate, just the most commonly used properties for `display`, `margins`, `paddings`, `position` and `size`). And with this we can do more while writing less.