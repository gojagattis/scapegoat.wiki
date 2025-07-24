On navigating to a particular resource route on the UI a list of the resources will be displayed, if they exist. By default this list is paginated and sorted by `created date` in descending order. 

Action buttons displayed on this page are controlled by user permissions. For example the `Add` button will only be displayed if the user has the permission to create a record. Similarly for the `edit` and `delete` buttons. 

The Search feature makes an API call. Currently it uses the search query language as described in [API - Filtering](API-%E2%80%90-Filtering). For example to search in the `users` resource where `username` contains `ab` we would need to type `username,contains,ab` in the search field. The more complex queries as described in [API - Filtering](API-%E2%80%90-Filtering) can also be keyed into the search field. 

The records grid can be sorted by any column by clicking on the column header. This makes an API call so fresh records are fetched depending on the column being sorted. Records are fetched in ascending order. Click the header again to toggle the order.

Clicking the `Add` button will change the display to a data entry form. We can manage the data for the resource as well as its relationships, if any.

Fields defined in the model schema get generated into a form as follows:

| Data type | Form field |
| --------- | ---------- |
| String    | Textfield  |
| Numeric   | Numeric textfield     |
| DateTime  | Date textfield     |
| Boolean   | Checkbox   |

Any fields marked as required in the model schema will be validated on the server-side upon form submission. Errors, if any, will be displayed on the UI.

If relations are not owned i.e. the resource does not create new records but can only assign existing records, then we have the option to display inline in the form or in a separate tab. To display inline add the relation in the model schema above the `updated` field. This will render it in the main from. To display the relationship in a separate tab, add it below the `updated` field in the model schema. Note that you will have to run the CLI tool for changes to take effect.

Similarly to hide a field or relation on the form, add it above `id` in the model schema.

Non-owned many-to-many relations like assigning multiple roles for a user will be displayed as a grid of checkboxes thus allowing for multiple simultaneous selections. Non-owned many-to-one relations like a single role for a user is displayed as a single-select dropdown or a grid of radio buttons.

Owned relations will appear as a separate tab. Clicking the tab will result in navigation to the relation's route. Only data associated with the parent relation will be displayed on the page. Click on the `Back` button or the parent tab to navigate back to the parent.