# EJ2 JavaScript

In this example, the Syncfusion JavaScript Scheduler is configured to allow users to edit existing events while preventing both creation and deletion. 

The popupOpen event is used to control the popup behavior. When a user clicks on an empty cell (e-work-cells), the popup is canceled by setting `args.cancel = true`, preventing new event creation. Additionally, the delete button inside the popup is programmatically disabled, ensuring that users cannot remove scheduled events. This setup is ideal for scenarios where maintaining the integrity of scheduled data is critical, such as in controlled environments or administrative dashboards. 

The Scheduler is initialized with a single event and a fixed date, demonstrating how to enforce edit-only permissions. This approach helps streamline user interaction, reduce errors, and ensure consistent scheduling behavior across the application. It also improves user experience by simplifying available actions and minimizing unintended modifications.
