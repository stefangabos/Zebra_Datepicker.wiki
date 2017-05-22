### Open the date picker by clicking another element

``` javascript
$('#datepickbtn').click(function(e) {

    // prevent default action on button (if any)
    e.preventDefault();

    // get reference to the plugin
    var plugin = $('#datepicker').data('Zebra_DatePicker');

    // if the datepicker is not already visible
    if (!$(this).data('dp_visible')) {

        // set a flag that the datepicker is visible
        $(this).data('dp_visible', true);

        // show the datepicker
        plugin.show();

    // if datepicker is already visisble
    } else {

        // set a flag that the datepicker is not visible
        $(this).data('dp_visible', false);

        // hide the datepicker
        plugin.hide();

    }

});
```

### Correct positioning of date picker icons attached to elements that were hidden at the time of initialisation

```js
// once $('#element') is made visible
var dp = $('#element').data('Zebra_DatePicker');
dp.update();
```