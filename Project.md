# Problem statement
Our current project has a few issues. Every time we make any minor changes to the code the entire system is deployed again. Thus increasing the downtime of the system. The application is not scalable either.

# Proposed Solution
We are planning on using a service mesh to implement load balancing and Blue-Green Deployment technique to reduce application downtime and increase the fault tolerance of the system by allowing safe and efficient roll back if there are any issues in the new release. The aim of the service mesh includes load balancing, authorization, and authentication, load balancing. In order to accomplish this, we have shortlisted two service mesh architectures - Istio and LinkerD. We will finalize one of these service meshes by preparing the use-case for our system and selecting the one which suits best for our system.

# Implementation plan
## Phase 3
First we will focus on fixing the existing bugs and also design the use-cases for our system. Based upon the use-cases design, we will select the service mesh which suits best for our system and finalize the system architecture.
## Phase 2
In the first phase we plan to spend some time researching about Istio and LinkerD. Once we have finalized a software, we will implement and test blue-green deployment.
## Phase 3
In the last phase we plan to implement load balancing and perform some JMeter testing.

# Extra Communication Links
* https://linkerd.io/2/overview/
* https://istio.io/docs/concepts/what-is-istio/
* https://martinfowler.com/bliki/BlueGreenDeployment.html
* https://blog.getambassador.io/cloud-native-patterns-canary-release-1cb8f82d371a
* https://www.nginx.com/resources/glossary/load-balancing/
* https://blog.christianposta.com/deploy/blue-green-deployments-a-b-testing-and-canary-releases/

