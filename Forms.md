Irving core comes with a collection of helper components for creating and handling forms. These helpers apply both for forms that are handled entirely within the front-end app and forms that need to be submitted to and handled by your CMS. Below is a list of these helpers and how they're used.

## `withFormHandler` higher-order component
This is the primary helper you'll need to manage any form within Irving. This component provides several pieces of useful functionality:
- Form state management and handling of various input types using [`react-use-form-state`](https://github.com/wsmd/react-use-form-state)
- Submission of forms to your CMS backend, including:
  - Management of the form data in global `redux` state.
  - Management of current form state (submitting, submitted, failed, validation) within global `redux` state.
  - Providing both of the above fields to your form component.

In order to use this component, you'll have to provide it with several pieces of information:
- Default form state. This is an object that should contain a default value for each field in your form.
- A name for your form. This can be any arbitrary string and will be used to:
  - Create the fully-qualified API endpoint to submit your form to
  - Set a key in global `redux` state in which your form data and state will be stored.
An example of what this might look like is:
```javascript
withFormHandler({
  name: '',
  email: '',
  message: '',
}, 'contact-form')(MyComponent);
```