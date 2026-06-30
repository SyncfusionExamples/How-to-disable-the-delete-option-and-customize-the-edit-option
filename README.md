# How to Disable the Delete Option and Customize the Edit Option in JavaScript Scheduler

This example repository demonstrates how to disable the delete functionality and customize the edit option in [JavaScript Scheduler](https://www.syncfusion.com/javascript-ui-controls/js-scheduler) using Syncfusion EJ2 components. It showcases event handling techniques to restrict user actions and provide a controlled scheduling experience where users can only edit existing events.

## Features

- Demonstrates disabling the delete button in the Scheduler popup
- Shows how to customize event editing behavior using the `popupOpen` event
- Prevents event creation from work cells while allowing editing
- Utilizes Syncfusion EJ2 JavaScript library via CDN
- Includes practical code examples for event popup customization

## Installation

1. Clone or download this repository
2. Open `Ej2.html` in your web browser
3. The Scheduler component will load with the sample data

## Usage

The example demonstrates:

1. **Disabling the Delete Button** - The `popupOpen` event handler disables the delete button for both QuickInfo and event edit dialogs
2. **Preventing Event Creation** - Work cells cannot be clicked to create new events
3. **Event Editing** - Existing events can still be edited

```javascript
popupOpen: function (args) {
    if (args.target.classList.contains("e-work-cells")) {
        args.cancel = true;
        return;
    }
    var buttonElement = (args.type === "QuickInfo") ? ".e-event-popup .e-delete" : ".e-schedule-dialog .e-event-delete";
    var deleteButton = document.querySelector(buttonElement);
    deleteButton.ej2_instances[0].disabled = true;
}
```

This code:
- Cancels event creation when work cells are clicked
- Targets the appropriate delete button based on popup type (QuickInfo or event dialog)
- Disables the delete button to prevent event deletion

## Documentation

- Syncfusion documentation: https://help.syncfusion.com/
- JavaScript Scheduler documentation: https://ej2.syncfusion.com/javascript/documentation/schedule/getting-started