# Example SMART on FHIR app
## Setup
Firstly, this needs to run on HTTPS - so you need to generate a self-signed certificate.

> [!NOTE]
> To keep MacOS happy with certificates, I recommend using `127.0.0.1` as the common name (CN) for the certificate.

To do this, run the following command
```
openssl req -newkey rsa:2048 -new -nodes -x509 -days 3650 -keyout key.pem -out cert.pem
```

### Run it!
To run, simply execute the command
```
 npx http-server -S -C cert.pem
```
