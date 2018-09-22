To push toward deployment automation and efficiency, Docker is used as a containerization technology in this project. I recommend running through the Microservice [Intro](https://github.com/JAgostoni/pghdotnet-containers/wiki/Microservices:-Intro) and [Lab](https://github.com/JAgostoni/pghdotnet-containers/wiki/Microservices:-Lab) prior to moving on to this section.

## Physical Hardware: Low Efficiency / Low Reliability
Long ago, without any virtualization or container technologies, developers deployed applications to physical servers. This led to generally under-utilized hardware which could take down your entire application with a simple crash or reboot.
![Physical Hardware](https://github.com/JAgostoni/pghdotnet-containers/blob/master/content/physical-hardware.png)
In addition to efficiency and reliability issues, all services on the server needed to run the same OS, libraries, etc.  Any changes to the software infrastructure would impact everything running on that box.  Because of this, additional servers were added to accommodate different libraries, etc.

## Virtualization: Better Efficiency / Reliability a little better
To solve this, PC servers started using virtualization technologies (VMWare made it great, but virtualization had been around a [long time](https://en.wikipedia.org/wiki/Timeline_of_virtualization_development)). This allowed companies to slice up a physical server into several smaller virtual servers.
![Virtual Servers](https://github.com/JAgostoni/pghdotnet-containers/blob/master/content/virtual-servers.png)
Now each virtual server could replace an entire physical server, isolating libraries and OS versions, etc.  While reliability was better, without advanced clustering/balancing/motion services applications were still subject to hardware failures.