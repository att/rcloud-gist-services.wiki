# SSL Configuration
The service supports running over HTTPS connections, this is supported out of
the box by the [Undertow ](http://undertow.io) servlet engine and configuration
options provided by [Spring Boot](https://projects.spring.io/spring-boot/).

## Configuration
The following configuration needs to be applied to the `application.yml` file:
```yaml
server:
  ssl:
    key-store: keystore.p12
    key-store-password: password
    key-store-type: PKCS12
    key-alias: alias
```

In addition you may want to change the port that the application is listening
on, this can be done by changing the `port` setting in the `server` section of
the `application.yml` e.g.
```yaml
server:
  port: 1234
```

## Resources
The following are useful resource to help with the configuration of SSL:
* [Spring Boot Configure SSL](https://docs.spring.io/spring-boot/docs/current/reference/html/howto-embedded-servlet-containers.html#howto-configure-ssl)
* [Enabling HTTPS in Spring Boot](https://drissamri.be/blog/java/enable-https-in-spring-boot/)
* [Create key store file with one command](http://stackoverflow.com/questions/37488090/create-keystore-file-with-one-command)
