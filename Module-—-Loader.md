```html
<div class="s-loader u-overlay" data-loader></div>
```

```scss
.s-loader {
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
      loaderAttribute: 'data-loader'
    },

    init: function(options) {
      var that = this;
      that.settings = $.extend(that.settings, options);
      $('body').addClass('modal-open');
      return $(window).load(function() {
        $("[" + that.settings.loaderAttribute + "]").addClass('hidden');
        return $('body').removeClass('modal-open');
      });
    }
  };
  Stencil.Loader.init();
}(window.jQuery);
```