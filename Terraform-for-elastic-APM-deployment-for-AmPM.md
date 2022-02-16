# Terraform for elastic APM deployment for AmPM
***

* @see `git@github.com:philips-labs/terraform-cloudfoundry-esapm.git` for upstream.

* @see `git@github.com:ps-sarath/sre-demo-springboot` for a sample app

## Steps to enable elastic APM for a spring boot apps.

Below is a sample manifest file.  

```
---
applications:
  - name: sre-demo
    memory: 1G
    random-route: true
    buildpacks:
      - https://github.com/cloudfoundry/java-buildpack/releases/download/v4.42/java-buildpack-v4.42.zip
    env:
      JBP_CONFIG_SPRING_AUTO_RECONFIGURATION: '{enabled: false}'
      SPRING_PROFILES_ACTIVE: cloud
      JBP_CONFIG_OPEN_JDK_JRE: '{ jre: { version: 17.+ } }'
   services:
      - elastic-apm-renewing-firefly
      - sre-demo-db

```

Please make sure to include the specific version of the build pack. JRE versions 
8,11 and 17 are supported.

`elastic-apm-renewing-firefly` is the elastic APM service instance and `sre-demo-db` is the postgresql instance. 
These are created throught [terraform-cloudfoundry-esapm](https://github.com/ps-sarath/terraform-cloudfoundry-esapm)

The application can be deployed using the following command.
```
$ cf push -f deploy/manifest.mf -p build/libs/${package.jar}
```



