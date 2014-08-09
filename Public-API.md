# Public API
**NOTE:** This guide refers to v4 of the component which is currently in beta stage

## Functions

###destroy()

Destroys the widget and removes all attached event listeners

----------------------

### toggle()

Toggles the visibility of the widget

----------------------

### show()

Shows the widget

----------------------

### hide()

Hides the widget

----------------------

### disable

disables the input field the component is attached

----------------------

### enable()

enables the input field the component is attached

----------------------

### getDate()

Returns the component's model current date, a ```moment``` object or ```null``` if not set.

----------------------

### setDate(newDate)

Takes a newDate ```string, Date, moment, null``` parameter and sets the components model current moment to it. Passing a ```null``` value unsets the components model current moment. Parsing of the newDate parameter is made using moment library with the ```options.forma```t and ```options.useStrict``` components configuration.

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

Gets the components model format

----------------------

### setDisabledDates(dates)

Sets the components model format

----------------------

### setEnabledDates(dates)

Set the components enabled dates. Takes an array of (```string```, ```Date```, ```moment```) objects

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

