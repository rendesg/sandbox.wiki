Welcome to the sandbox wiki!

# Building an ESB with Open Source tools - Part I.

## Introduction

One of our recent projects was to create an ESB solution with the following requirements:
- it should use open source tools and libraries
- it should provide high-availability and be transactional
- it should be traceable and monitorable
- it should built upon a JavaEE platform (Java8) and on WildFly application server (these was mandatory for our client so that's about it)
- it should support automatic tests
- it should have an active, future-proof technology with active community
- the ESB would mostly handle synchronous/asynchronous request-response patterns
- the ESB should support WebService and file transport, encryption, compression etc.
- the ESB should be highly customizeable (see a bit later)   

Well, that's a lot to consider. 

## Definitions

First things first: we should clarify, that ESB is quite a broad-range term which could mean a small integration library as well as a StarDestroyer-class Integration Platform as well. 

I think this article covers these differences and further points to consider quite well:
http://www.infoq.com/articles/ESB-Integration 

## Research

First of all I had to decide, on which (open source) framework/tool should I build an entire, easily customizeable ESB solution? Let's see, what kind of options we have here.

Below you can find what I have learned from the available ESB options. Of course these are not based on first-hand experiences, so please feel free to correct these descriptions in any way.

### JBoss ESB

http://jbossesb.jboss.org/

JBoss ESB is a free, open source and once quite popular complete ESB solution with additional services, built upon (not surprisingly) JBoss AS. Since it has been abandoned in 2013, I didn't consider this as a viable option.

### SwitchYard

http://switchyard.jboss.org/

In the JBossSOA Platform 6, JBoss ESB has been replaced by SwitchYard, which is a lightweight "service delivery" framework. It is basically built upon Apache Camel, joining Java EE, BPM, rules, orchestration, and routing into one runtime. The project is still active and has a moderately active community.

### JBoss Fuse

http://www.jboss.org/products/fuse/overview/

Yes,Fuse is a third JBoss-related ESB product. It is based on de facto integration standards (Apache Camel, Apache CXF, Apache ActiveMQ) and adds some additional features like OSGi support (with Apache Karaf) and monitoring (based on hawtio). Although it is open-source, in order to use it in production you should aquire a Red Hat subscription (see http://www.jboss.org/products/fuse/download/), and similarly to other JBoss products, it's quite a complex bundle with a lot of setup, configuration and pain. JBoss Fuse is still and active project and has a good community though.

### Mule ESB

https://www.mulesoft.com/platform/soa/mule-esb-open-source-esb

Mule is one of the first open source, lightweight ESB solution. It is quite popular, however it lacks options for extension / integration with other libraries, it's open source version is quite restrictive (e.g. monitoring requires enterprise features) and the community is small as well. 

### Spring Integration

http://projects.spring.io/spring-integration/

Pivotal has also come up with an own project to cover the support Enterprise Integration Platform. It works well with other Spring applications. Unfortunately here you don't have a Domain Specific Language (DSL), which means here we cannot tackle the problems on the right abstraction level, we have to deal with channels and pipes directly (https://dzone.com/articles/light-weight-open-source). As a consequense, it doesn't really provides a good practices for testing routes specifically. 

### Apache Camel 

http://camel.apache.org/index.html

Apache Camel is not a complete ESB solution, but lightweight yet comprehensive integration library. Since it is a library, you can apply it in a small standalone application as well as in a full-blown JavaEE system as well. It is a de-facto standard library in the java-based ESB world, since many Integration Suites and complex ESB solution are based on Camel. No surprise, that it has the most plugins and connectors available, its community is the most active one, and according to many reviews, it can tackle most integration use-case easily.

### Apache Synapse

http://synapse.apache.org/

Apache has its own ESB solution, called Synapse. It claim to be a lightweight ESB, but according to professionals, this is rather a mediation engine for Axis2. Unfortunately it has been abandoned after version 2.1 in 2012, so this couldn't be an option for us.

### Apache ServiceMix

http://servicemix.apache.org/

ServiceMix is a complete Integration container which includes
 - Apache Camel (mediation & routing)
 - Apache CXF (web services)
 - Apache Karaf (OSGi support)
 - Apache MQ (reliable messaging)

This solution is still under active development and has quite a good community, but it lacks commercial support (once it was Fuse ESB) and tooling.

### Summary

Here I have summarized a table about the available ESB frameworks and libraries, as of 30th January 2016.

| Framework / Tool  | Short description | Based on | Latest version | Licencing | Popularity | Support | Community | Learning curve |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| [JBoss ESB](http://jbossesb.jboss.org/)  | ESB Framework | JBoss AS | 4.12 (2013.03.25) | GPL | negligible | none | none | ? |
| [JBoss SwitchYard](http://switchyard.jboss.org/) | ESB Framework | Apache Camel | 2.0 (2015.05.29) | Apache 2.0 (not sure if free for production) | moderate | great (JBoss) | moderate | ? |
| [JBoss Fuse](http://www.jboss.org/products/fuse/overview/)  | Integration Platform | OSGi | 6.2.1 (2015.12.07) | ASL (subscription needed) | great (JBoss) | great | great | steep |
| [Mule ESB](https://www.mulesoft.com/platform/soa/mule-esb-open-source-esb) | Integration Platform | - | 3.7 (2015.07.01.) | CPAL (subscription needed)  | moderate | great (MuleSoft) |  moderate | ? |
| [Spring Integration](http://projects.spring.io/spring-integration/) | ESB Framework | Spring FW | 4.2.4 (2015.12.17.) | Apache 2.0 | great | good (Pivotal) | great | good |
| [Apache Synapse](http://synapse.apache.org/) | ESB Framework | - | 2.1 (2012.01.06.) | Apache 2.0 | negligible | none | moderate (WSO2) | ? |
| [Apache ServiceMix](http://servicemix.apache.org/) | Integration Platform | Camel, OSGi, Karaf, MQ | 6.1 (2015.11.24.) | Apache 2.0 | moderate | none | good | good |
| [Apache Camel](http://camel.apache.org/index.html) | Integration Library | - | 2.16.2 (2016.01.22.) | Apache 2.0 | superb | none | superb | great |

Remarks: 
* We haven't considered [WSO2 ESB](http://wso2.com/products/enterprise-service-bus/), simply because we didn't know/hear about this platform at the time of the research, but definitely worth a look!
* The options in JBoss Enterprise Application Platform are continously growing, the newest member in this family is the Fabric8, an open source Integration Platform, which was designed to work in the cloud. It has very interesting features as well, check it out [here](http://fabric8.io/#/welcome)

## Our decision and summary

In the end we have decided to go with *Apache Camel*, building a custom ESB solution "from the ground up", due to the following reasons:
* we didn't have much budget so any commercial or subscription-based solution was not an option
* Apache Camel is a very simple tool which easily integrated in almost any application 
* Apache Camel has a superb integration philosophy & approach and fast learning curve 
* with small PoCs we could quickly confirm that it can meet to most of our requirements almost out-of the box
* Apache Camel comes with great functionality for
  * WebServices, MQs, Files, FTP
  * it is based on EIP patterns (aggregation, routing, transformation etc.) 
  * Encryption, Compression
  * Monitoring (JMX)
* Apache Camel has a great community - at the early, planning stages I asked various, conceptual questions in the Camel forums and I always got fast and exhaustive answers, and sometimes Camel developers answered these themselves - I am still very grateful to you, guys!

*Please note* that as usually, in this area there isn't a silver bullet neither. Always assess the requirements to your needs and choose the right Tool/ESB solution for your custom needs.

In the next section, we'll continue how we created a custom ESB solution based on open source tools like Camel.