Welcome to the sandbox wiki!

# Building an Open Source ESB - Part I.

## Introduction

One of my recent projects was to create an ESB solution with the following requirements:
- it should use open source tools and libraries
- it should provide high-availability and be transactional
- it should be traceable and monitorable
- it should built upon a JavaEE platform (Java8) and on WildFly application server (these was mandatory for our client so that's about it)
- it should support automatic tests
- the ESB would mostly handle synchronous/asynchronous request-response patterns
- the ESB should support WebService and file transport
- the ESB should be highly customizeable (see a bit later)   

Well, that's a lot to consider. 

## Research

First of all I had to decide, on which (open source) framework/tool should I build an entire, easily customizeable ESB solution? Let's see, what kind of options we have here.

Here we should clarify, that ESB is quite a broad-range term which could mean a small integration library as well as a StarDestroyer class integration suite as well. I think this article covers these differences and further points to consider quite well:
http://www.infoq.com/articles/ESB-Integration 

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