Irving's Form API is intended for processing and validation of front-end form submissions. Form functionality is added via the [`@irvingjs/forms`](https://www.npmjs.com/package/@irvingjs/forms) npm package. Some common use-cases for this API might be a contact or newsletter sign-up form.

## Creating a new endpoint
Out of the box, Irving only offers one option for for the format of a form submission endpoint: a path nested under `/form` at your configured `API_ROOT_URL`. Example: `https://content.irving.com/wp-json/irving/v1/form/my-contact-form`.

## API Response
The `withFormHandler` component expects responses for form submissions to be returned in a specific format. The fields for the API response are detailed here:
- **`redirect`**: URL to which user should be redirected after a successful form submission.
- **`validation`**: Object containing keys for each form field. Each key can contain text relaying a message (error, tooltip, etc.) about that particular form field.

## Loading the data
This endpoint (and the entire form submission and response flow) is handled by the `withFormHandler` higher-order React component. More information on usage of that component can be found in the [Forms section](https://github.com/alleyinteractive/irving/wiki/Forms).


