# QGIS code sprint (almost) live!

14 developpers and contributors to QGIS and QGIS servers met in city of Lyon in France the 12 th and 13th december 2016
![Brainstorm over QGIS server architecture](https://pbs.twimg.com/media/CzeE0MOWIAApshA.jpg:large)
## Common view
Just after coffee, a common brainstorming to share the global vision over QGIS server :


# Day 1
![Alt text]QGIS brainstorm
<img src="https://cdn.rawgit.com/haubourg/566b34b4321be57366116e8a354245bc/raw/1e8f0a646197a9b72f9af92e4f5a709ec664c7a3/QGIS_Code_Sprint_Lyon_Mindmap.svg">

## Work being done by each one:

### Oslandia (Hugo Mercier)
QEP 74 from Martin Dobias over Qgis layer registry refactoring will bring multiple project support.
Oslandia would like to work on a prototype

- get rid of the old map renderer (https://github.com/qgis/QGIS/pull/3809 by Paul Blottiere)
- avoid too much gui dependencies
- prototype
- finish pull request
- work on SLD FE
- Functionnality Matrix

### 3 Liz (David Marteau)

- architecture: NGINX + QGIS server cluster
  - deploy cluster of fcgi apps sucks
  - hacking around plugins to get syslog logging
  - Server cache invalidation not working over NTFS (inotify problem).


- RABBITMQ + qgis server cluster
  - fcgi not applicable
  - Embedding is very basic (no control over I/O)

- Qgis server Services as pllugins like providers
- python loader

- response object
  - should be python compliant
  - enable streaming
  - do not presume HTTP being the protocol response format
  - Provide I/O falicities

- implemented: abstract interfaces / service registry / native loader
- Work in Progress
  - python loader
  - Tests
  - Write Services

See https://github.com/dmarteau/QGIS

### Heavy discussion on plugin architecture 

 boundless Alessandro Passotti
 request for an external cache to allow scaling / load balancing system
 each qgis instance should be able to centralize cache (qgis server node farm use case) to avoid cache duplication

 Discussion,"do we need a project cache? "
 why not just export a binary blob when saving qgs project? No more xml parsing then.

### Camptocamp

* Performance test for QGIS 2 and QGIS 3
* Add environment variables to manage configuration of test (server, warm up, users, etc.)
* Profiling of the server: [Callgrind](https://dl.dropboxusercontent.com/u/106773293/profiling_qgis_server.png)
  * Slowness in initializing the layers at each request: will be solved by the new QProject
  * Big perf problems saving the PNG in GetMap. Will be investigated.

## Tracking of what is done during Code sprint

![group 1](https://pbs.twimg.com/media/CzexGBYXcAAqYQZ.jpg)

![group 2](https://pbs.twimg.com/media/CzexGBcWEAAMgZE.jpg)

1. https://github.com/qgis/QGIS/pull/3809 - replace QgsMapRenderer has been merged. During this work Paul noticed that multithread rendering on server side worked, but that all tests failed. One hypothesis is that tests are not compatible with multithread rendering. If that's verified, we could expect huge performance improvements on rendering! A good candidate for day-2 work. 

2. Performance benchmark framework improvements

## Group picture
![group picture](https://pbs.twimg.com/media/CzjwfxeXgAA61Sa.jpg)

# Day 2
Second day started with following points for each:

### 3 LIZ
* work on backport recent compliance server OGC CITE improvements to 2.18 and 2.14 (original work from Marco)
* work on implementing modular approach in server 

### Oslandia
* testing multiprocessing rendering branch 
* architecture refactor
* play CITE compliance tests and check [New documentation](https://github.com/mhugent/QGIS-Website/blob/62ffc592435f15d8409cca1895aec2f0ce7f84ec/source/site/getinvolved/development/qgisdevelopersguide/ogcconformancetesting.rst)

### Boundless (ElPaso)
* Server Doc

Still heavy discussion about caching of projects. Is a cache really mandatory (again)? 

### Camptocamp

* Performance tests:
  * Test QGIS 3 and QGIS 2 (results)
  * Prepare Multithreading settings in QGIS3 config
* QGIS Server Optimization from performance test results
* Diagrame legends improvment
* Processing: QEP#84


## End meeting

### FUTURE WORK
-> add issues to the QEP:
 - get ride of the server project parser, replace itby new QGsProject non sigleton (by january 2017)
 - Cache mecanism to upper lever, simplify cache and invalidation policy
 - OGC compliancy (CITE). Scripts couldn't yet be tested during the script (nginx problems). Plans are to run them and integrate them in a Travis test suite. 
 - Integration of the new module architecture by 3Liz. work in progress
 - Multithreading branch tested. Works but still work needs to be done to check if threading really happens.
 - Stretching bug found in the server, 3liz did fix it
 - Performance profiling by C2C. Saving png seems time consuming. Could by related to a fancy qt filter applied by default. Describing the method for profiling could be shared, docker images are already in C2c Github https://github.com/camptocamp/ms_perfs
 - 3liz tested compiling expression to postgis, but there are still issues. 
 - Another need raised about testing security issues like SQL injections
 - 
 
 
  