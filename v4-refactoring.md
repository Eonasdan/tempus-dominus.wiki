### Changes to v3 code

* Defined a [Public API](https://github.com/Eonasdan/bootstrap-datetimepicker/wiki/Public-API) and hide rest of functions, variables so that all configuration options can be changed dynamically

* `hide()`, `show()`, `toggle()`, `enable()`, `disable()` and the rest of setter functions now support chaining. ie `$('#id').data('DateTimePicker').format('DD-MM-YYYY').minDate(moment()).defaultDate(moment()).show()` works

* Refactor all UI click functions and put them as functions in the actions array private variable

* Refactor template building process to seperate functions according to what they do

* Remove some styles that where hardcoded in the javascript code

* Replace previous - next buttons with configurable icons

* change `language` option name to `locale` to be inline with moment naming

* Refactor all code that changes the picker.date to change it through the setValue function to allow one place for validation logic (min/max/weekdaysenabled etc) and also one place for emmiting dp.change events

* Embedded #402 all data-date-* variables are more readable and also match with the ones in the configuration object

* added a second way to define options as data attributes. Instead of adding distinct `data-date-*` config options you can now also pass a `data-date-options` attribute containing an object just the same as the options object that `element.datetimepicker` constructor call takes

* The v4 code includes all fixes up to v.3.1.0

* Added `toggle()` to the public API which toggles the visibility of the DateTimePicker

* Refactored set function to be included in the setValue function

* Implemented [#130](https://github.com/Eonasdan/bootstrap-datetimepicker/issues/130) by introducing a boolean `options.calendarWeeks` and `calendarWeeks()` api function

* Implemented [#328](https://github.com/Eonasdan/bootstrap-datetimepicker/issues/328), [#432](https://github.com/Eonasdan/bootstrap-datetimepicker/issues/432), [#426](https://github.com/Eonasdan/bootstrap-datetimepicker/issues/426)

* Implemented [#141](https://github.com/Eonasdan/bootstrap-datetimepicker/issues/141) and [#283](https://github.com/Eonasdan/bootstrap-datetimepicker/issues/283)

* Added a testing framework using jasmine and phantom.js


 