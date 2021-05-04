## Main Stack

* React - for composing reusable components
* React Router - for client side routing
* SASS - CSS preprocessor for nesting styles and writing mixins and functions
* Babel - for enabling React v17 new JSX Transform
* Snowpack - for building frontend files and starting a localhost for local development

## Additional Dependencies

* Font Awesome - for the icons
* Classnames - for joining multiple classnames
* HTML React Parser - for parsing strings into HTML elements

## Why React?

I prefer both React and Vue over Angular and honestly I like Vue more than React (I haven't tried Svelte though, I might try it in the future). But I chose React because most companies use React and that's why I'm currently learning React and have more knowledge with it than Vue.


## Why SASS?

SASS offers a lot of features and in my opinion this is what CSS should become. Nesting in SASS works great with BEM CSS methodology. In regular CSS, we have to type the `block` part of BEM over and over throughout our CSS files. But with SASS, we can nest our classes without increasing specificity like so:

```
// SASS
.nav
  background-color: gray

  &__item
    padding: 1em

  &__item--active
    color: yellow


// Output CSS
.nav {
  background-color: gray;
}

.nav__item {
  padding: 1em;
}

.nav__item--active {
  color: yellow;
}

```
SASS also have mixins and functions to simplify our workflow. One small example is the mixin we use in our code `fx-vertical`.<br>
Instead of writing:
```
display: flex
flex-direction: column
```
We can just use `+fx-vertical` and SASS will inject the above properties in the style rule.

## New JSX Transform?

With this new JSX Transform, we don't need to import React when creating components. Of course, we still need to import `useState`, `useEffect`, etc. :D . For more info, head over [here.](https://reactjs.org/blog/2020/09/22/introducing-the-new-jsx-transform.html)<br>

## Why Snowpack?

It is a relatively new file bundler like Webpack. The creators claim that it is faster than Webpack both when watching and building files when doing local development and also building for production, and it is really fast. And for the most part it is easy to use, almost no configuration needed and almost no plugins needed. Unlike Webpack that needs a lot of loaders to do something, Snowpack can handle most file preprocessing on its own. For more info, head over [here.](https://www.snowpack.dev/reference/supported-files). I can't recommend it for big budget enterprise projects though because of its small community and lack of support for other technologies. But for small projects, this is great.
