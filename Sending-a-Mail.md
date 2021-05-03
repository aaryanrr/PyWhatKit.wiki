**Function:** `send_mail(email_sender: str, password: str, subject: str,
              message: str, email_receiver: str) -> None`

This function is used to send emails. The SMTP hostname is automatically determined on the basis of the email domain being used.

Example: `pywhatkit.send_mail("test@gmail.com", "password", "Test Mail", "This is a test email", "testrecv@gmail.com")`

The password here is the App Password that you can get from your Email Account Settings. There are various guides online on how to setup these. We recommend you to store the message in a variable if it is a long message so that the code remains readable. <br>

Please make sure the Credentials you have entered are correct otherwise you may get an Error!