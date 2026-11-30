

## Dependency maintenance
* Avoid unnecessary dependencies
* Regularily review dependencies (security, quality, license compliance)
* Use dependencies provided by the OS
* Use proper tools for listing outedated vulnerable checking



## 3rd Part Software
The use of 3rd party software/libraries is a common means to increase development speed and to avoid reinventing the wheel. In todays world, a project without 3rd party libraries is virtually impossible to implement in reasonable time. Therefore we will be using 3rd party tools and libraries and we have to keep a few things in mind when doing so:

*  The licenseing model of the 3rd party software must be understood and be acceptable for DTAG (see below for a tool to gather information about 3rd party licenses). Also take care of further licenses being imported by the used library
*  3rd party libraries must only be used, when they are activiley maintained. When using closed source software, there must be a maintainer who is capable of fixing bugs and delivering patches (this usually means you need a commercial maintenance agreement)
*  Only use 3rd party libraries from trusted sources and make sure you understand the potential risks associated with the new library (potential risks: security frauds, lack of stability, unknown transitive dependencies etc.).
