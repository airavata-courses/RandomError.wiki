# Final Problem statement
In our existing system, the entire is deployed which increases the downtime for our system. To reduce the downtime, we have implemented the Blue-Green deployment. Initially, we shortlisted two service mesh architectures - Istio and LinkerD. As mentioned in our project proposal, we tried implementing both Istio and LinkerD. We came across many issues while implementing LinkerD, so we decided to continue with Istio. 
We did the JMeter testing as well and observed that the system throughput increased significantly.

# Problem Statement Development:

Phase 1: In Phase 1, we fixed the existing bugs (Displaying the plots on the UI and displaying the session result) and finalized with Istio.
Issues:
1. A suggestion to display plots to the UI
2. Session management unable to retrieve data

Phase 2: In Phase 2, we implemented and tested Green-Blue deployment with Istio.
Issues:
1. implement blue green deployment

Phase 3: We implemented JMeter testing.
Issues:
1. Test Load Balancing using JMETER (after implementing istio)

# Methodology:

# Implementation

Implementation of Istio:
1. Install Istio
2. Deploying new version after each modification
3. Configuring Blue/Green Deployment

Implementation of LinkerD:
1. Install LinkerD onto the cluster
2. Install config and control-plane.
3. Apply YAML files and perform injection.

# Conclusions and Outcomes:
Implementing Green/Blue deployment decreased the downtime of the system. From JMeter testing, it can be concluded that the throughput of the system increased significantly. 