This guide is aimed to contributors wishing to understand the internals of the code in order to change/evolve the component. 

**Note:** this guide refers to **version 4** which is currently in beta and will be updated as we progress

## Introduction
This component consists actually of 2 subcomponent UI widgets one for the date and one for the time selection process. The developers can configure which of those are needed and also the granularity that the component will allow the users to select a date/time. Developers also choose the format that the selected datetime will be displayed in the input field.
The component uses on ```jQuery```, ```moment.js``` and ```bootstrap``` libraries.

## Code
### Private variables

* ```defaults``` - This variable holds the default options object

* ```picker``` - Reference pointer to the created instance

* ```date``` - Holds the moment object for the model value of the component. Please don't directly manipulate this variable unless you **REALLY** know what you are doing. Use ```setValue()``` function to set it. It handles all component logic for updating the model value

* ```viewDate``` - Holds the currently selected value that the user has selected through the widget. This is not the model value this is the view value. Changing this usually requires a subsequent call to ```update()``` function

* ```options``` - Holds an object with the curently set options for the specific instance of the component. Don't directly change the properties of that object use the public API methods instead. DO NOT expose this object or its properties outside of the component.

* ```icon``` - Holds a reference to the icon element on the DOM for the widget or false if the element is a simple input field

* ```localeData``` - Holds a reference to the moment.js localeData for the currently set locale of the component. Use this to retrieve locale specific values

* ```element``` - Holds the DOM element this instance is attached to

* ```input``` - Hold the DOM input element this instance is attached to

* ```unset``` - A boolean variable that holds if the component's model has a value or not

* ```component``` - Holds a reference to the .input-group DOM element that the widget is attached or false if it is attached directly on an input field

* ```use24hours``` - Holds whether the component uses 24 hours format or not. This is initialized on the ```init()``` function

* ```id``` - A unique Number for each component's instance

* ```minViewMode``` - Holds the Numeric equivelant of the options.minViewMode parameter

* ```widget``` - Holds a reference to the DOM element containing the widget

* ```viewMode``` - Hold the state of the current viewMode for the DatePicker subcomponent

* ```actions``` - An object containing all the functions that can be called when the users clicks on the widget

* ```datePickerModes``` - An array of objects with configuration parameters for the different views of the DatePicker subcomponent

### Private functions

#### Widget related

* ```getDatePickerTemplate()``` - returns a string containing the html code for the date picker subcomponent

* ```getTimePickerTemplate()``` - returns a string containing the html code for the time picker subcomponent

* ```getTemplate()``` - returns a string with containing the html code for all the DateTimePicker component

* ```place()``` - handles the placement of the widget's dropdown

* ```updateMonths()``` - updates the html subpage related to the months for Date picker view

* ```updateYears()``` - updates the html subpage related to the years for Date picker view

* ```fillDate()``` - updates the html subpage related to the days for Date picker view

* ```fillHours()``` - Creates the hours spans for the hours subview of the Time subcomponent

* ```fillMinutes()``` - Creates the minutes spans for the hours subview of the Time subcomponent

* ```fillSeconds()``` - Creates the seconds spans for the hours subview of the Time subcomponent

* ```fillTime()``` - Creates the main subview of the Time subcomponent

* ```update()``` - updates the UI of part of the widget

* ```fillDow()``` - Creates the day names in the days subview on the Date subcomponent

* ```fillMonths()``` - Creates the month spans for the months subview of the Date subcomponent

* ```createWidget()``` - creates the UI widget

* ```showMode(dir)``` - toggles between the various subpage related views of the DateTimePicker


#### Events related

* ```notifyEvent(e)``` - Use this function when you want to send en event to listener this could be used as a filter later

* ```stopEvent(e)``` - Shortcut for stopping propagation of events

* ```doAction(e)``` - Proxy function to call all the UI related click events

* ```keydown(e)``` - Function to trap 

* ```change(e)``` - Listener function to track change events occuring on the ```input``` dom element the component is attached to

* ```attachDatePickerElementEvents()``` - Attaches listeners to the existing DOM elements the component is attached to. Called upon construction of each datetimepicker instance

* ```detachDatePickerElementEvents()``` - Detaches listeners from the DOM element the component is attached to. Called on ```destroy()```

* ```attachDatePickerWidgetEvents()``` - Attaches listeners on the components widget. Called on ```show()```

* ```detachDatePickerWidgetEvents()``` - Detaches listeners on the components widget. Called on ```hide()```



#### Model related

* ```setValue(targetMoment, dontNotify)``` - Sets the model value of the component takes a moment object and optionally a flag if you don't want to send a change event. An error event will be emmited if the targetMoment does not pass the configured validations


#### Utilities

* ```indexGivenDates (givenDatesArray)``` - Function that takes the array from setEnabledDates and setDisabledDates public functions and stores them in a format to enable quick lookup

* ```isInEnableDates(date)``` - Checks whether if the given moment object exists in the enabledDates array

* ```isInDisableDates(date)``` - Checks whether if the given moment object exists in the disabledDates array

* ```dataToOptions()``` - Parses data-date-* options set on the input dom element the component is attached to

* ```isInFixed()``` - 

* ```padLeft(string)``` - 

* ```parseInputDate(date)``` - Parses a date parameter with moment using the component's ```options.format``` and ```options.useStrict```. It return a ```moment``` object or false if ```parsedMoment#isValid()``` returns ```false```. Use this to parse date inputs from outside the component (public API calls).

* ```init()``` - Initializes the component. Currently called when the component instance is created
