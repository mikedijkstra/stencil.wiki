```html
<div class="loader overlay" data-loader></div>
```

```scss
.loader {
  @include background-image('loader.gif');
  background-size: 50px auto;
  background-color: white;
  z-index: 9999; 
}
```

```js
!function($) {
  window.Stencil = window.Stencil || {};
  Stencil.Loader = {
    settings: {
      loaderAttribute: 'data-loader',
      delay: 0
    },

    init: function(options) {
      var self = this;
      self.settings = $.extend(self.settings, options);
      $('body').addClass('modal-open');
      return $(window).load(function() {
        setTimeout(function() {
          $("[" + self.settings.loaderAttribute + "]").addClass('hidden');
          return $('body').removeClass('modal-open');
        }, self.settings.loaderAttribute);
      });
    }
  };

  Stencil.Loader.init();
}(window.jQuery);
```