# Integrating Elastic APM 

### Terraform script 

Clone the terraform script from - https://github.com/philips-labs/terraform-cloudfoundry-esapm

### APM Server Configuration

Give name to APM server in main.tf file 

<img width="1253" alt="PastedGraphic-10" src="https://user-images.githubusercontent.com/99237439/156153514-9787f9c4-c95c-4950-9d24-1462b9828e78.png">

### APM URL 

Once APM is deployed a Service key and APM url will be generated

<img width="1253" alt="PastedGraphic-11" src="https://user-images.githubusercontent.com/99237439/156154683-9349162e-b7d4-45eb-828b-df4a8390bae5.png">

### Verify APM service in CF

Command : CF services 

Elastic APM with the givem name should be visible in the list of available services 

### Get Service keys 

Command for getting service keys : CF Service-keys "name of the APM deployed"

command for getting credentials to login to kibana: CF service-key "name of the APM deployed" "service-key"

### Binding Microservice to APM

Provide path to application .Jar file, buildpack details and APM service details in Manifest.yml file

Command : CF push

![PastedGraphic-20](https://user-images.githubusercontent.com/99237439/156301577-06039a2c-c266-4967-b297-f47e5eb2645e.png)

### Validate in Kibana

Once application is pushed to Cloud Foundry, application logs/metrics should be populated in Kibana.

<img width="1304" alt="PastedGraphic-14" src="https://user-images.githubusercontent.com/99237439/156159309-bf7b374c-faf5-4321-92bf-bdc13ccb1d44.png">







