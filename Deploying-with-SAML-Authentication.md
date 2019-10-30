Create your conf and logs docker volumes if you haven't already.

```
docker volume create --name your-app-conf
docker volume create --name your-app-logs
```

Create your SAML keystore. This is a public/private key pair your application uses for signed/encrypted interactions with the identity provider. You can default through with `Unknown` for all the answers.

```
docker run --rm -it -v your-app-conf:/app/conf openjdk \
       keytool -genkeypair -keystore /app/conf/saml-keystore.jks \
       -storepass <your password> \
       -keypass <your other password> \
       -keyalg RSA -keysize 2048 -validity 3650
```

Download metadata from the IDP (identity provider - the server you will redirect to for authentication).

```
docker run --rm -it -v your-app-conf:/app/conf centos \
       curl -o /app/conf/saml-idp-metadata.xml https://idp.stanford.edu/metadata.xml
```

Create/edit your application's configuration file (app.properties) to make sure it has SAML enabled.

```
docker run --rm -it -v your-app-conf:/app/conf centos \
       vi /app/conf/app.properties
```

Make sure the `insecure.fake.security` and `insecure.dev.mode` properties are not set, and that the `public.url` is set to a correct, externally accessible address for your server, and is using `https` (e.g. `public.url=https://your-app.stanford.edu`).

Add or adjust the SAML related properties:

```
security.authenticator=saml
saml.keystore.path=conf/saml-keystore.jks
saml.keystore.password=<your password from -storepass above>
saml.key.password=<your password from -keypass above>
saml.idp.metadata=/app/conf/saml-idp-metadata.xml
saml.sp.id=https://your-app.stanford.edu/
saml.sp.metadata=conf/saml-sp-metadata.xml
```

Start your container.

```
# Just an example, adjust as necessary
docker run -p 8000:8080/tcp \
       -v your-app-conf:/app/conf \
       -v your-app-logs:/app/logs \
       --link your-app-postgres:postgres \
       -d --name your-app vertx-template
```

Hit the login page to initialize SAML (force it to create the `saml-sp-metadata.xml` file). Adjust the port and context based on your configuration.

```
curl http://localhost:8000/secure-app/login
```

Get the metadata for your application.

```
docker exec -it your-app cat conf/saml-sp-metadata.xml
```

Copy the contents of that file and put it into the UIT self-service tool:

```
https://spdb.stanford.edu/spconfigs/new
```

Go get a cup of coffee. It can take a while for this to take effect. Then try accessing your application in a new private browser window using the public URL.

And if you are using workgroups, open a ticket with UIT https://stanford.service-now.com/it_services?id=sc_cat_item&sys_id=21cfc2684fdf6e0054c23f828110c77e with request 'Please release workgroup [ name of your workgroup e.g.  med-research-it:irb-validity-web ] attributes under the stem “med-research-it:*” for the SP registered in SPDB as EntityId [ your ID here e.g. https://mhealth-dev.stanford.edu ]. I am an owner for that workgroup and stem.'