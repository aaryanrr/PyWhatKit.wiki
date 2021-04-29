Custom Exceptions present within PyWhatKit library

* CountryCodeException <br>
  This exception is raised when the Phone Number passed as a string to the `sendwhatmsg` and `sendwhatmsg_to_group` function does not contain the country code. The country code is something that starts with + like `+91` is for India and so on. For Example, the Correct form to pass an Indian Phone Number is `+912345678900`.

* CallTimeException <br>
  This exception is raised when the 

* InternetException <br>
  This exception is raised when the the host machine is not connected to the Internet.
  