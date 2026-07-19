# Opora OTP Autofill Test

Vue 2 static test page for checking SMS OTP autofill behavior on iOS and
Android. It uses Vue 2 from CDN and does not require a build step.

## Deploy to Vercel

Deploy this folder as a static project. No build command is required.

After deploy, open the Vercel URL on the phone, for example:

```text
https://opora-otp-autofill-test.vercel.app/
```

Then send SMS from Postman using only the hostname from the browser address bar:

```text
Ваш код підтвердження: 123456

@opora-otp-autofill-test.vercel.app #123456
```

Do not include `https://`, a path, or a port in the SMS domain line.

## Run locally

```powershell
cd C:\eOpora\repos\OporaOtpAutofillTest
python -m http.server 8088 --bind 0.0.0.0
```

Open from this computer:

```text
http://localhost:8088/
```

Open from a phone connected to the same Wi-Fi network:

```text
http://192.168.0.165:8088/
```

For that local URL, send SMS:

```text
Ваш код підтвердження: 123456

@192.168.0.165 #123456
```

Note: a local IP/HTTP test is useful to verify the frontend field and SMS format
mechanics. The strongest iOS test is an HTTPS page whose hostname exactly
matches the SMS domain line.
