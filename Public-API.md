**Status of this document**: DRAFT

**NOTE:** This guide refers to v4 of the component which is currently in beta stage

## Functions

###destroy()

Destroys the widget and removes all attached event listeners

----------------------

### toggle()

Shows or hides the widget

#### Emits

* ```dp.hide``` - if the widget is hidden after the toggle call

* ```dp.show``` - if the widget is show after the toggle call

----------------------

### show()

Shows the widget

#### Emits

* ```dp.show``` - if the widget was hidden before that call

----------------------

### hide()

Hides the widget

#### Emits

* ```dp.hide``` - if the widget was visible before that call

----------------------

### disable()

Disables the input field, the component is attached to, by adding a ```disabled="true"``` attribute to it. If the widget was visible before that call it is hidden.

#### Emits

* ```dp.hide``` - if the widget was visible before that call

----------------------

### enable()

Enables the input field, the component is attached to, by removing ```disabled``` attribute from it.

----------------------

### getDate()

Returns the component's model current date, a ```moment``` object or ```null``` if not set.

----------------------

### setDate(newDate)

Takes a newDate ```string, Date, moment, null``` parameter and sets the components model current moment to it. Passing a ```null``` value unsets the components model current moment. Parsing of the newDate parameter is made using moment library with the ```options.format``` and ```options.useStrict``` components configuration.

**Note:** If you pass a moment object in newDate that has a different locale from the components set language the locale of the moment object will be switched to match the components set language.

#### Throws

* ```TypeError``` - in case the ```newDate``` cannot be parsed

#### Emits

* ```dp.change``` - In case ```newDate``` is different from current moment

----------------------

### setFormat(format)

Takes a [moment.js](http://momentjs.com/docs/#/displaying/format/) format ```string``` and sets the components  ```options.format```. This is used for displaying and also for parsing input string either from the input attibute or the ```setDate()``` function.

**Note:** this is also used to determine if the TimePicker sub component will display the hours in 12 or 24 format.

----------------------

### getFormat()

Returns the component's ```options.format``` ```string```

----------------------

### setDisabledDates(dates)

Takes an ```[``` ```string``` or ```Date``` or ```moment``` ```]``` of values and disallows the user to select those days. Setting this takes precedence over ```options.minDate```, ```options.maxDate``` configuration. Also calling this function removes the configuration of options.enabledDates if such exist.

**Note:** These values are matched with ```Day``` granularity.

----------------------

### setEnabledDates(dates)

Takes an ```[``` ```string``` or ```Date``` or ```moment``` ```]``` of values and allows the user to select only from those days. Setting this takes precedence over ```options.minDate```, ```options.maxDate``` configuration. Also calling this function removes the configuration of options.disabledDates if such exist.

**Note:** These values are matched with ```Day``` granularity.

----------------------

### getDisabledDates()

Returns an array with the currently set disabled dates on the component.

----------------------

### getEnabledDates()

Returns an array with the currently set enabled dates on the component.

----------------------

### setMaxDate(maxDate)

Takes a maxDate ```string, Date, moment, boolean:false``` parameter and disallows the user to select a moment that is after that moment. If a ```boolean:false``` value is passed ```options.maxDate``` is cleared and there is no restriction to the maximum moment the user can select.

**Note:** If maxDate is before the currently selected moment the currently selected moment changes to maxDate

#### Throws

* ```TypeError``` - if maxDate parameter cannot be parsed using the ```options.format``` and ```options.useStrict``` configuration settings

* ```TypeError``` - if maxDate parameter is before ```options.minDate```

#### Emits

* ```dp.change``` - if the new maxDate is after currently selected moment

----------------------

### setMinDate(minDate)

Takes a minDate ```string, Date, moment, boolean:false``` parameter and disallows the user to select a moment that is before that moment. If a ```boolean:false``` value is passed the ```options.minDate``` parameter is cleared and there is no restriction to the miminum moment the user can select. 

**Note:** If the minDate parameter is after the currently selected moment the currently selected moment changes to minDate parameter

#### Throws

* ```TypeError``` - if minDate parameter cannot be parsed using the ```options.format``` and ```options.useStrict``` configuration settings

* ```TypeError``` - if minDate parameter is after ```options.maxDate```

#### Emits

* ```dp.change``` - if the new minDate is after currently selected moment

----------------------

### setDaysOfWeekDisabled(daysOfWeek)

Takes an ```[``` ```Number```:```0``` to ```6``` ```]``` and disallow the user to select weekdays that exist in this array. This has lower priority over the ```options.minDate```, ```options.maxDate```, ```options.disabledDates``` and ```options.enabledDates``` configuration settings.

----------------------

### getDaysOfWeekDisabled()

Returns an array with the ```options.daysOfWeekDisabled``` configuration setting of the component.

----------------------

### getLanguage()

----------------------

### setLanguage(language)

----------------------

### getPickDate()

----------------------

### setPickDate(boolean)

----------------------

### getPickTime()

----------------------

### setPickTime(boolean)

----------------------

### getUseMinutes()

----------------------

### setUseMinutes(boolean)

----------------------

### getUseSeconds()

----------------------

### setUseSeconds(boolean)

----------------------

### getUseCurrent()

----------------------

### setUseCurrent(boolean or string)

----------------------

### getMinuteStepping()

----------------------

### setMinuteStepping(number)

----------------------

### getMinDate()

Returns the currently set moment of the ```options.minDate``` or ```false``` if not set

----------------------

### getMaxDate()

Returns the currently set moment of the ```options.maxDate``` or ```false``` if not set

----------------------

### getShowToday()

----------------------

### setShowToday(showToday)

----------------------

### getCollapse()

----------------------

### setCollapse(collapse)

----------------------

### getDefaultDate()

----------------------

### setDefaultDate(defaultDate)

----------------------

### getIcons()

----------------------

### setIcons(icons)

----------------------

### getUseStrict()

----------------------

### setUseStrict(useStrict)

----------------------

### getDirection()

----------------------

### setDirection(direction)

----------------------

### getSideBySide()

----------------------

### setSideBySide(sideBySide)

----------------------

### getWidgetParent()

----------------------

### setWidgetParent(widgetParent)

----------------------

### getMinViewMode()

----------------------

### setMinViewMode(newMinViewMode)

----------------------

### getViewMode()

----------------------

### setViewMode(newViewMode)

