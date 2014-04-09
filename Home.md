# Welcome

This is an open sourced version of some internal libraries I developed. It comprises a few modules:
* guice - an application framework built on top of [Google Guice](https://code.google.com/p/google-guice/), [Thymeleaf](http://www.thymeleaf.org/) and [Hibernate 4](http://hibernate.org/) to simplify the process of writing REST services and simple web projects
* stdlib: misc. useful functions library (some of which are obsolete due to the Apache Commons project). One interesting aspect is Timecode and SampleCount which are designed to ease the process of working with SMPTE Timecode in Java
* index-service: a very simple, naive service registry
* carbon-client: API to simplify working with Harmonic/Rhozet Carbon instances using their socket interface (and processing Carbon's XML format)

# Getting Started

 * There is a guide to building an application at [[Your First RESTful Application]], it shows how to build a simple JAX-RS and Guice application designed to run in a standard servlet container (Apache Tomcat recommended). After that you'll probably want to read the [[Best Practises for data driven REST Applications]]