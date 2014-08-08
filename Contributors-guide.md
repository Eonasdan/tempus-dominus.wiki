# Contributors guide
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
* ```getDatePickerTemplate()```
* ```getTimePickerTemplate()```
* ```getTemplate()```
* ```place()```
* ```updateMonths()```
* ```updateYears()```
* ```fillDate()```
* ```fillHours()```
* ```fillMinutes()```
* ```fillSeconds()```
* ```fillTime()```
* ```update()```
* ```fillDow()```
* ```fillMonths()```
* ```createWidget()```
* ```showMode(dir)```

#### Events related
* ```notifyEvent(e)```
* ```stopEvent(e)```
* ```doAction(e)```
* ```keydown(e)```
* ```change(e)```
* ```attachDatePickerEvents()```
* ```detachDatePickerEvents()```
* ```attachDatePickerGlobalEvents()```
* ```detachDatePickerGlobalEvents()```

#### Model related
* ```setValue(targetMoment, dontNotify)```

#### Utilities
* ```indexGivenDates (givenDatesArray)```
* ```isInEnableDates(date)```
* ```isInDisableDates(date)```
* ```dataToOptions()```
* ```isInFixed()```
* ```padLeft(string)```
* ```init()```

