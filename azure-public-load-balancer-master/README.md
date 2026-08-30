# Azure Public Load Balancer Configuration

## Overview
Implementation of an Azure Public Load Balancer to distribute incoming Internet traffic across a backend pool of Virtual Machines for high availability.

## Key Implementation Steps
* Provisioned a Public Load Balancer with a dedicated Public IP Address frontend configuration.
* Configured backend target pools consisting of web server virtual machines.
* Defined HTTP/TCP health probes and load balancing routing rules to direct external web requests.
* Validated failover and load distribution across backend instances.