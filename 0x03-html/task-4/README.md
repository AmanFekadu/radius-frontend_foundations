# Validation Test Results

| field | input used | expected result | actual result |
|     
| Full name (required) | *(left blank)* | Browser blocks submission and prompts to fill out this field. | Browser blocked submission and showed a required field message. |
| Email (required,  type="email" ) |  student.example.com  | Browser blocks submission because  @  is missing. | Browser blocked submission and reported an invalid email format. |
| Full name ( minlength="2" ) |  A  | Browser blocks submission because input is shorter than 2 characters. | Browser blocked submission and noted the text is too short. |
| Username ( pattern="[A Za z0 9]{4,16}" ) |  ab!  | Browser blocks submission because it does not match 4–16 letters or numbers. | Browser blocked submission and displayed the format/title message. |
| Estimated weekly study hours ( min="1" ,  max="80" ) |  95  | Browser blocks submission because value is above 80. | Browser blocked submission and indicated the value must be 80 or less. |
| Preferred start date ( min="2026 01 01" ,  max="2027 12 31" ) |  2025 05 10  | Browser blocks submission because date is before  2026 01 01 . | Browser blocked submission and indicated the date must be on or after  2026 01 01 . |
| Password ( minlength="8" ) |  pass12  | Browser blocks submission because length is under 8 characters. | Browser blocked submission and noted the password is too short. |
| Agreement checkbox ( required ) | *(unchecked)* | Browser blocks submission until the agreement box is checked. | Browser blocked submission and prompted to check the box. |

#  GET  vs.  POST  and Observed Query String

    GET :  Sends form inputs appended to the URL as a query string (for example,  register.html?q=quiet+desk  when searching  quiet desk ). Because parameters appear in the URL,  GET  works well for searches, filters, and bookmarkable or shareable requests, though it should not be used for sensitive data like passwords.
    POST :  Sends form data inside the HTTP request body rather than the URL query string. This is appropriate for actions like registration ( action="/submit" method="post" ) where data is being submitted to create or update a record and shouldn't be exposed in the address bar.

#  submit ,  reset , and  button  Types

    type="submit" :  Submits the form to its  action  URL (after running native HTML5 form validation).
    type="reset" :  Resets fields in the form back to their initial default values without submitting the form.
    type="button" :  Does not submit or reset a form by default; it acts as a general push button (typically wired to custom behavior when needed).

# Why Browser Validation Alone Is Not Enough

  Client side validation runs in the user's browser and can be bypassed easily—for example, by editing or removing attributes in DevTools, disabling validation, or sending raw HTTP requests directly to the server with tools like  curl  or scripts.
  A real server must still validate, type check, sanitize, and enforce business rules on all incoming data before storing or processing it, protecting data integrity and security.