Enabling Elasticsearch & Kibana in CF using Terraform script.

[Using Elasticsearch from HSDP marketplace.]

### Architecture 

<img width="462" alt="image" src="https://user-images.githubusercontent.com/99237439/156138721-9e82c1c3-60ce-4680-b656-0d2b0921b19e.png">

### Terraform Script 

Clone the Terraform Scripts form Github Link: https://github.com/saikumarkrack/terraform-cloudfoundry-esapm

### Enable Elasticsearch and Kibana in CF 

Using HSDP elastic service from CF marketplace 

<img width="1258" alt="PastedGraphic-15" src="https://user-images.githubusercontent.com/99237439/156165392-8ca5ba2d-3a9e-4c6e-a201-bdb8a44b423b.png">

### Space and Org Variables in data.tf 

Declare variables in data.tf

<img width="1280" alt="PastedGraphic-17" src="https://user-images.githubusercontent.com/99237439/156165909-ae36de1e-a7d9-4512-aabc-f6383dac8434.png">

### Passing Variables to Kibana.tf 

Pass values to environment variables 

<img width="1261" alt="PastedGraphic-18" src="https://user-images.githubusercontent.com/99237439/156166387-88813d0c-037b-46c3-a75a-9ad150a0c10c.png">

### Deploy Elasticsearch, APM and Kibana 

Terraform commands to deploy : Terraform Plan and
                     Terraform Apply

### Kibana Login Credentials 

Command for getting service keys : CF Service-keys "name of the APM deployed"

command for getting credentials to login to kibana: CF service-key "name of the APM deployed" "service-key"

### Kibana URL 

Command : CF Apps

Open the Kibana Url in the browser and enter the login credentials obtained from the previous step.

<img width="1280" alt="PastedGraphic-21" src="https://user-images.githubusercontent.com/99237439/156302621-f6c19b45-2555-4f03-b355-0745bc795558.png">

