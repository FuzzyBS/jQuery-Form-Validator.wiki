# Example use of Google reCaptcha

Just going by memory here to get a quick start on this page. _**I will verify that the code is functional before this page is complete and ready to be pulled.**_

### HTML:
```html
<form id="myForm">
    <input type="text" id="name" name="name" required placeholder="Name...">
    <input type="hidden" id="grecaptcha" name="grecaptcha" 
        data-validation="recaptcha" 
        data-validation-recaptcha-sitekey="..." 
        data-validation-recaptcha-size="compact" 
        data-validation-recaptcha-theme="dark">
    <button type="submit">Submit</button>
</form>
```

### JS:
```js
$(function(){
    'use strict';
    $('#myForm').validate({
        modules: 'security, disableSubmit',
        reCaptchaSitekey: '...',
        reCaptchaSize: 'compact',
        reCaptchaTheme: 'light',
        onModulesLoaded: function() {
        },
        onSuccess: function() {
            /* put your AJAX code here */
        },
    });
});
```

### PHP:
```php
<?php 
    require('Recaptcha');
?>
```
