<a name="readme-top"></a>

# 

what do i still need to do? Analyzing Data Using Graph Queries
PuppyGraph is a graph query engine that connects to an existing data source rather than storing the data directly. Read the following documentation.

Introduction: https://docs.puppygraph.com/
Query UI: https://docs.puppygraph.com/graph-visualization/query-ui/
Graph Explorer: https://docs.puppygraph.com/graph-visualization/graph-explorer/

Now, take a look at the use case demos listed here.
https://github.com/puppygraph/puppygraph-getting-started/tree/main/use-case-demos

Work through at least three of these use cases. You can do this work either on your own machine or using an EC2 instance through Vocareum under the Graph Databases lab. Using your own machine may be easier if you have adequate resources—CPU, storage, memory, etc. In either case, you’ll use Podman or Docker Compose to spin up the containers. If you use your own machine, you’ll connect to various web interfaces using localhost. If you use an EC2 instance, things get a bit more complicated. You’ll need to expose the remote port from the instance, You don’t want to do this on the open web for security reasons. Instead, you can use SSH port forwarding so that the traffic to the port is tunnelled over an SSH connection. You can follow this guide to set up port forwarding.

https://medium.com/@dminhk/how-to-connect-amazon-ec2-using-ssh-local-port-forwarding-fa45a6291d9

There’s also a VS Code extension that automates some aspects of SSH tunneling:
https://code.visualstudio.com/docs/remote/ssh

--------------------------------------------------------------------------------------------------------------------------
== We're Using GitHub Under Protest ==

This project is currently hosted on GitHub.  This is not ideal; GitHub is a
proprietary, trade-secret system that is not Free and Open Souce Software
(FOSS).  We are deeply concerned about using a proprietary system like GitHub
to develop our FOSS project. I have a [website](https://bellKevin.me) where the
project contributors are actively discussing how we can move away from GitHub
in the long term.  We urge you to read about the [Give up GitHub](https://GiveUpGitHub.org) campaign 
from [the Software Freedom Conservancy](https://sfconservancy.org) to understand some of the reasons why GitHub is not 
a good place to host FOSS projects.

If you are a contributor who personally has already quit using GitHub, please
email me at **bellKevin@pm.me** for how to send us contributions without
using GitHub directly.

Any use of this project's code by GitHub Copilot, past or present, is done
without our permission.  We do not consent to GitHub's use of this project's
code in Copilot.

![Logo of the GiveUpGitHub campaign](https://sfconservancy.org/img/GiveUpGitHub.png)

<p align="right"><a href="#readme-top">back to top</a></p>
