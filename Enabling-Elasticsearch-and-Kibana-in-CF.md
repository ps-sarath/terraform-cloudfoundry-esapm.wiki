Enabling Elasticsearch & Kibana in CF using Terraform script.

[Using Elasticsearch from HSDP marketplace.]

### Architecture 

<img width="462" alt="image" src="https://user-images.githubusercontent.com/99237439/156138721-9e82c1c3-60ce-4680-b656-0d2b0921b19e.png">

### Terraform Script 

Terraform Script Github Link: https://github.com/philips-internal/ampm-sre-a3-elastic-apm

### Enable Elasticsearch and Kibana in CF 

Using HSDP elastic service from CF marketplace 
cf_space is used for creating namespace for Elastic APM and Kibana 

<img width="1277" alt="PastedGraphic-26" src="https://user-images.githubusercontent.com/99237439/157219255-c798789e-ef69-46e4-a942-30e36f6ae68b.png">

### Space and Org Variables

Pass values to org, space in terraform.tfvars  

<img width="742" alt="PastedGraphic-24" src="https://user-images.githubusercontent.com/99237439/156969733-f2e875da-a77b-49fa-a21e-2ec73032cf2b.png">

### Deploy Elasticsearch, APM and Kibana 

Terraform commands to deploy : Terraform Plan and
                     Terraform Apply

### Kibana Login Credentials 

Command for getting service keys : CF Service-keys "name of the APM deployed"

command for getting credentials to login to kibana: CF service-key "name of the APM deployed" "service-key"

### Kibana URL 

Command : CF Apps

Open the Kibana Url in the browser and enter the login credentials obtained from the previous step.

<img width="1247" alt="PastedGraphic-27" src="https://user-images.githubusercontent.com/99237439/157219621-a3a5ad3c-58b4-4cdf-9301-70ebfe6731f6.png">

