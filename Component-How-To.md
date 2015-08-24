# Component How-To

:construction_worker: Underlying architecture is going to be deprecated and might change... :bowtie:

This document aims to explain how to implement new MDR Components.

## General

* :grey_exclamation:Have a look at the `Button` and `Card` Components for references on _folder structure_ and _code style_.

* Keep it *pragmatic*, meaning don't add more functionality than needed.

* Add a `README.md` to every component, providing code examples and a property table.

* Create a new Component for every MDL BEM Block and Element.

* A Component should be named after the MDL BEM Block, written in _PascalCase_. Elements should be prefixed with its Block's name. Modifiers should be named after MDL BEM Modifiers, written in _camelCase_; add shorthands if applicable (e.g. `Button` has modifiers `rippleEffect` and `ripple`).

* Add new Components to the [project's readme](https://github.com/nikvm/material-design-react/blob/master/README.md#components).

* :grey_exclamation:You can find [auto-generated Components](https://gist.github.com/nikvm/e3abd7dfc8bbe9d9c073) for _copy-paste-improve_ inside the [_auto-generated_ branch](https://github.com/nikvm/material-design-react/tree/auto-generated).

## `mdlHook` Decorator

Every Component is decorated with the [mdlHook decorator](https://github.com/nikvm/material-design-react/blob/master/src/lib/mdl-hook.jsx) which creates a higher order Component, that turns provided props into MDL CSS classes and provides lifecycle methods for upgrading/ downgrading a Component via MDL's [mdlComponentHandler](https://github.com/google/material-design-lite/blob/master/src/mdlComponentHandler.js).

### Notes

* Read the [inline documentation for the decorator function](https://github.com/nikvm/material-design-react/blob/master/src/lib/mdl-hook.jsx) and read the code to learn what's going on.

* A higher Order Component's `displayName` should be of form `MDR:ComponentName`.

* The decorator `config` should provide a boolean property for each MDL modifier listed in the Component documentations at <http://www.getmdl.io/components/index.html> inside *Configuration options* table.

## Component `class`

The Component `class` lists further props and implements a `render()` method as usual.

### Notes

* A Component may take further properties (besides MDL modifiers). Think carefully about what to add as we do not intent to cater every use case. __If in doubt, let's discuss.__

* Add child Components (BEM Elements) as properties of the Component `class` for they may be used as `<Class.Child />`.

---

Please see this guide as ever evolving. If you think something is unclear or missing from this guide, open an issue and be welcome to also open a pull request. :octocat:

