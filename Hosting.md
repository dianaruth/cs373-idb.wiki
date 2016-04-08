## <a name='Overview'></a>Overview
[SWE Wars](http://www.swewars.me/) is hosted on Rackspace through [Carina](https://getcarina.com) which is a cloud service that uses Docker to run a container runtime environment. [Namecheap](https://www.namecheap.com/) is used for our DNS.

##<a name='Docker'></a>Docker && Carina
Docker is a tool that packages an application into containers that run as isolated processes on the host operating system. This allows containers to be much more portable and efficient compared to virtual machines. Docker offers a 'toolbox' that contains several utilities to manage your application. Ultimately, we only used a few Docker tools in our project: Docker machine to create our virtual machine, Docker compose to run the application from the containers, and Docker login to login to our Docker repo.

We used these references to help with our dev process:

Creating and connecting a cluster: https://getcarina.com/docs/tutorials/create-connect-cluster/

Using Docker with a web app: https://getcarina.com/docs/tutorials/develop-a-python-web-application/

##<a name='Namecheap'></a>Namecheap
Namecheap allowed us to provide a nice-looking web address instead of an IP address to access the site. 