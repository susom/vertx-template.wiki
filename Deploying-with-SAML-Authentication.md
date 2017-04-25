# Setting up SAML authentication for the vertx-template

Create your conf and logs docker volumes

```
docker volume create --name your-app-conf
docker volume create --name your-app-logs
```

Go to the docker config directory for your container

```
sudo bash
cd /var/lib/docker/volumes/your-app-conf/_data
```

Create your app.properties

```
vi app.properties
  # add whatever properties your app needs
  # also add the following SAML properties:
security.authenticator=saml
saml.keystore.path=conf/saml-keystore.jks
saml.keystore.password=<your password>
saml.key.password=<your other password>
saml.idp.metadata=/app/conf/saml-idp-metadata.xml.uit
saml.sp.id=https://your-app.stanford.edu/
saml.sp.metadata=conf/saml-sp-metadata.xml
```

Download metadata for the UIT and IRT IDPs

```
curl https://idp.stanford.edu/metadata.xml > saml-idp-metadata.xml.uit
```

Start your docker container and use it to generate the public/private key pair for your application (SP).

```
docker exec -it your-app keytool -genkeypair -keystore conf/saml-keystore.jks -storepass <your password> -keypass <your other password> -keyalg RSA -keysize 2048 -validity 3650
```

Restart your container

```
docker restart your-app
```

Open a private browser window and hit the authenticated end point for your app

```
https://your-app.stanford.edu/your-stuff/
```

You should see an error page from idp.stanford.edu about an "Unsupported Request"

There should now be an SP metadata file in your conf directory

```
cat saml-sp-metadata.xml
```

Copy the contents of that file and put it into the UIT self-service tool:

```
https://spdb.stanford.edu/spconfigs/new
```

Go get a cup of coffee - it can take a few minutes for this to take effect. Then try doing the authentication again in a new private browser window.

