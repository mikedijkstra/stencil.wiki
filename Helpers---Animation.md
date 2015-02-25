# Animation

### Animate (mixin)
Add default transition to selector.

Set `$default-animation` in `global/_variables`

##### Usage
```scss
.class {
  @include animate;
}
```

##### Output
```scss
@include transition($default-animation);
```

### Transition (mixin)
Add vendor prefixes for CSS transition

##### Usage
```scss
.class {
  @include transition(opacity 0.2s ease, background 1s linear);
}
```

##### Output
```css
.class {
  -webkit-transition: opacity 0.2s ease, background 1s linear;
  -moz-transition: opacity 0.2s ease, background 1s linear;
  -ms-transition: opacity 0.2s ease, background 1s linear;
  -o-transition: opacity 0.2s ease, background 1s linear;
  transition: opacity 0.2s ease, background 1.s linear;
}
```
