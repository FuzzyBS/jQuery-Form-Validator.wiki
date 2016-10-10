# Example use of Google reCaptcha

Just going by memory here to get a quick start on this page. _**I will verify that the code is functional before this page is complete and ready to be pulled.**_

### HTML:
    <form id="myForm">
        <input type="text" id="name" name="name" placeholder="Name..." 
            data-validate="required">
        <input type="hidden" id="grecaptcha" name="grecaptcha" 
            data-validate="recaptcha" 
            data-validate-recaptcha-site-key="..." 
            data-validate-recaptcha-size="compact" 
            data-validate-recaptcha-style="dark">
        <button type="submit">Submit</button>
    </form>

### JS:
    $(function(){
        'use strict';
        $('#myForm').validate({
            modules: 'security, disableSubmit',
            onModulesLoaded: function() {
            },
            onSuccess: function() {
                /* put your AJAX code here */
            },
        });
    });

### PHP:
    require('Recaptcha');
