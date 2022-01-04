## Spring Cloud Azure Service Bus Support For Spring JMS Design

## Overview

This module aims to provide Spring JMS implementation integrated with Service Bus, which should provide the following components:

- All kinds of configuration provider
- Connection Factory to provide AMQP connection to Service Bus



## Problems

1. Only direct ServiceBusJmsConnectionFactory implementation is used, which does not provide the caching feature for JMS administered resources, e.g. Connection, Session, Consumer, and producer.
2. The direct implementation is not production ready for its low workload as per consuming efficiency.



## Goals

1. Implement caching and pooled implementation for JMS ConnectionFactory using spring-jms lib and pooled-jms lib.

2. Provide auto-configure options for the connection factory and listener container.