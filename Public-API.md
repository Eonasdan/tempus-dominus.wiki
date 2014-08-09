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

### disable

Disables the input field the component is attached by adding a ```disabled="true"``` attribute to it. If the widget was shown before that call it is hidden.

#### Emits

* ```dp.hide``` - if the widget was visible before that call

----------------------

### enable()

enables the input field the component is attached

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

###setFormat(format)

Takes a [moment.js](http://momentjs.com/docs/#/displaying/format/) format ```string``` and sets the components date format.

----------------------

### getFormat()

Returns the component's format ```string```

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

----------------------

### setDisabledDates(disabledDates)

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

----------------------

### getDaysOfWeekDisabled()

----------------------

### getLanguage()

----------------------

### setLanguage(language)

----------------------

### getPickDate()

----------------------

### setPickDate(pickDate)

----------------------

### getPickTime()

----------------------

### setPickTime(pickTime)

----------------------

### getUseMinutes()

----------------------

### setUseMinutes(useMinutes)

----------------------

### getUseSeconds()

----------------------

### setUseSeconds(useSeconds)

----------------------

### getUseCurrent()

----------------------

### setUseCurrent(useCurrent)

----------------------

### getMinuteStepping()

----------------------

### setMinuteStepping(minuteStepping)

----------------------

### getMinDate()

----------------------

### getMaxDate()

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

### getEnabledDates()

----------------------

### setEnabledDates(enabledDates)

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

### getDaysOfWeekDisabled()

----------------------

### setDaysOfWeekDisabled(daysOfWeekDisabled)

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

