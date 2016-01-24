Welcome to the sandbox wiki!

# Building an Open Source ESB with Apache Camel

## Introduction

One of my recent projects was to create an ESB solution with the following requirements:
- it should use open source tools and libraries
- it should provide high-availability and be transactional
- it should be traceable and monitorable
- it should built upon a JavaEE platform (Java8) and on WildFly application server (these was mandatory for our client so that's about it)
- the ESB would mostly handle synchronous/asynchronous request-response patterns
- the ESB should support WebService and file transport
- the ESB should be highly customizeable (see a bit later)   

Well, that's a lot to consider. 

## Research

First of all I had to decide, on which (open source) framework should I build an entire, easily customizeable ESB solution? Let's see, what kind of options we have here.

### JBoss ESB

JBoss ESB is a free, open source and once quite popular ESB Solution with additional services, built upon (not surprisingly) JBoss AS. Since it has been abandoned, I didn't consider this as a viable option.

http://jbossesb.jboss.org/

