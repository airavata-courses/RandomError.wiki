# Final Problem statement
In our existing system, the entire is deployed which increases the downtime for our system. To reduce the downtime, we have implemented the Blue-Green deployment. Initially, we shortlisted two service mesh architectures - Istio and LinkerD. As mentioned in our project proposal, we tried implementing both Istio and LinkerD. We came across many issues while implementing LinkerD, so we decided to continue with Istio. 
We did the JMeter testing as well and observed that the system throughput increased significantly.

# Problem Statement Development:
## Phase 1: Installing Istio and LinkerD
Issues:
1. display plots to the UI: https://github.com/airavata-courses/RandomError/issues/69
2. Session management retrieve data takes time to reflect:https://github.com/airavata-courses/RandomError/issues/79
3.install Istio: https://github.com/airavata-courses/RandomError/issues/72
4. install LinkerD: https://github.com/airavata-courses/RandomError/issues/105


## Phase 2: Implementing Blue-Green Deployment and Load Balancing.
Issues:
1. implement blue-green deployment: https://github.com/airavata-courses/RandomError/issues/45
2. implement LoadBalancing: https://github.com/airavata-courses/RandomError/issues/98


## Phase 3: JMeter testing.
Issues:
1. Test Load Balancing using JMETER (after implementing istio): https://github.com/airavata-courses/RandomError/issues/99

# Methodology and Implementation:
## Phase 1:
We started with fixing some existing issues in the services like displaying the result radar data that was saved in the Kubernetes pods on the ui and fixed the inconsistencies in the data retrieved by the session management service.
We then installed Istio and LinkerD.
We faced some issues during the installation of LinkerD, to be specific there were issues in the deployment of service pods and sidecar proxies of LinkerD, thus we decided to go ahead with Istio.

## Phase 2
In Phase 2, we implemented Blue-Green deployment and load balancing with Istio.
### Blue-Green deployment: 
One of the issues we were facing with our existing system from Project2 was long downtimes. There were time during the peer review when we would deploy a new code because of which system would shut down to deploy the new code and the peer reviewer would not be able to access the application for sometime, this often misled the reviews in thinking that the system went down because the service they were testing was faulty or our Kubernetes set our was faulty(eg:.https://github.com/airavata-courses/RandomError/issues/58). To solve this issue we have used canary deployment and blue green deployment. 
We always have one version of the application which live and running properly, then we deploy an updated version of the application. While this new version is being deployed the old version of the application is still up and running, therefore the end user can continue using the website without any trouble. Once the new version of the application is deployed we then shift a small percentage of the traffic to the new version of the website. This will allow us to test the application on the production environment by exposing it to only a small percentage(20%) of users. Once we are confident that the new version is running perfectly and there are no major issues we shift all of the traffic to the new version of the service. If incase we face any issues with the new version we can easily route the traffic back to the previous version and safely roll out the new version of the application.
Thus eliminating long downtimes and reducing the risk of losing users due to website crashes. 

### LoadBalancing:
In Project 2 Load Balancing was handled by the Kubernetes. We wanted to see for ourselves why people prefer using services meshes over Kubernetes to handle load balancing. This also helped us understand how load balancing actually works as we saw the flow of the traffic using Kiali. 

# Implementation
## Phase 1:
### Installation of Istio:
1. Install Istio
2. Deploy istio sidecars
3. Set up Kiali
4. Install Istioctl

### Installation of LinkerD:
1. Install LinkerD onto the cluster
2. Install config and control-plane.
3. Apply YAML files and perform injection.

## Phase 2:
### Blue-Green Deployment:
1. Create and set up a standard for versioning services deployments.
2. Change docker-compose file, Jenkinsfile and config.yaml files of each service to incorporate versions.
3. Create Istio gateways to manage routing to different versions of each service.
4. Create DestinationRules for the gateways.
5. Create VirtualServiceRules for the gateways.
6. Deploy multiple versions of a service.
7. Route traffic between the versions using the Istio gateway.

### LoadBalancing:
1. Create a gateway to handle load balancing.
2. Create destination rules with load balancing specifications for the gateway.
3. Set Istio INGRESS_HOST and INGERSS_PORT.
4. Update the the service type to LoadBalancer.

# Evaluation: 
To test out the system you can just open http://149.165.170.111:30127 url in multiple tabs. You will notice that the versions changes in the tabs according to the defined routing rules. 

We have also implemented JMeter testing to check the throughput after load balancing and have noticed a considerable improvement.
The following graphs show how the throughput increased due to load balancing.
![Phase 2 (Before Istio with Load Balancing): JMeter Result for 1000 users 3 Replicas, Throughput: 371.577/min](https://github.com/airavata-courses/RandomError/blob/blue-deployment/Graph-1000.PNG)
**Phase 2 (Before Istio with Load Balancing):** JMeter Result for 1000 users 3 Replicas.\
**Throughput:** 371.577/min

![Phase 3 (Istio with Load Balancing): JMeter Result for 1000 users 3 Replicas, Throughput: 8800.235/min ](https://github.com/airavata-courses/RandomError/blob/blue-deployment/LoadBalanced-Istio-Graph-1000.PNG)
**Phase 3 (Istio with Load Balancing):** JMeter Result for 1000 users 3 Replicas.\
**Throughput:** 8800.235/min 

# Conclusions and Outcomes:
Implementing Blue-Green deployment has reduced the problems faced by users due to new or faulty deployments, by reducing the application downtime and enabling quick and easy rollout of faulty versions. From JMeter testing, it can be concluded that the throughput of the system increased significantly. 

# Team Member Contributions:
## Bhakti

#### Fixes on the existing bugs - 
1. Session management unable to retrieve data<br/>
https://github.com/airavata-courses/RandomError/commit/68720bdbff5fdd91069abae9b5d20dbb78d6c344

2. session service failing on kube master<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/74

3. istio issue in session services<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/75

4. Fix the database queries for retrieving session data<br/>
https://github.com/airavata-courses/RandomError/commit/68720bdbff5fdd91069abae9b5d20dbb78d6c344

5. Search History takes time to reflect<br/>
https://github.com/airavata-courses/RandomError/commit/68720bdbff5fdd91069abae9b5d20dbb78d6c344

#### Green/Blue Deployment using LinkerD
1. Install namerctl<br/>
kubectl apply -f <br/>
https://raw.githubusercontent.com/joatmon08/k8s-services-bluegreen/master/linkerd/turquoise-namerd.yaml

2. Create YAML file for session-retrive service<br/>
https://github.com/airavata-courses/RandomError/commit/b2ef7b28c3e3779aaacc21763c38ca99acf91a8c<br/>
https://github.com/airavata-courses/RandomError/commit/4eec573b9e900519132c2468a141ee2aa5155262

3. Create YAML file for session-store service<br/>
https://github.com/airavata-courses/RandomError/commit/9afbf9bfb7bdbb66ce553430cbb75c331c926530<br/>
https://github.com/airavata-courses/RandomError/commit/6ffe39ec4db7b03cb8d98c5539dc9d9131ea4b4c

4. Modified Jenkins file for LinkerD<br/>
https://github.com/airavata-courses/RandomError/commit/90fb0c83c783ddc6361fb31a6c33896e15ce32b7

5. Update the Docker Compose file for LinkerD<br/>
https://github.com/airavata-courses/RandomError/commit/b2b93286581b5da74ca0c9748c326cd7785e02c1

6. Create YAML file for Data retrieval microservice<br/>
https://github.com/airavata-courses/RandomError/commit/a6d8bd5d4cf7759573475224fa309f292ae4ba22<br/>
https://github.com/airavata-courses/RandomError/commit/b2ef7b28c3e3779aaacc21763c38ca99acf91a8c

7. Create a YAML file for Data Modeling microservice<br/>
https://github.com/airavata-courses/RandomError/commit/41f7daa7c0c668b76017551fc4cead9ec9b1f59c<br/>
https://github.com/airavata-courses/RandomError/commit/91ce7d329aaa181ec7520ea1500f4a344e8c8d57

8. Apply YAML files for LinkerD on kube master<br/>
https://github.com/airavata-courses/RandomError/commit/213b5ec4d4511efcdfb7a53303dd2779222c66fd

9. Inject YAML files for LinkerD on kube master<br/>
Steps:<br/>
kubectl get deploy/ui-api-l0.1 -o yaml | linkerd inject - \ | kubectl apply -f -<br/>
kubectl get deploy/ui-api-l0.2 -o yaml | linkerd inject - \ | kubectl apply -f -<br/>
kubectl get deploy/data-modeling-deployment-l0.1 -o yaml | linkerd inject - \ | kubectl apply -f -<br/>
kubectl get deploy/data-modeling-deployment-l0.2 -o yaml | linkerd inject - \ | kubectl apply -f -<br/>
kubectl get deploy/data-retrieval-deployment-l0.1 -o yaml | linkerd inject - \ | kubectl apply -f -<br/>
kubectl get deploy/data-retrieval-deployment-l0.2 -o yaml | linkerd inject - \ | kubectl apply -f -<br/>
kubectl get deploy/session-store-deployment-l0.1 -o yaml | linkerd inject - \ | kubectl apply -f -<br/>
kubectl get deploy/session-store-deployment-l0.2 -o yaml | linkerd inject - \ | kubectl apply -f -<br/>
kubectl get deploy/session-retrieve-deployment-l0.1 -o yaml | linkerd inject - \ | kubectl apply -f -<br/>
kubectl get deploy/session-retrieve-deployment-l0.2 -o yaml | linkerd inject - \ | kubectl apply -f -<br/>
kubectl get deploy/usermanagement-l0.1 -o yaml | linkerd inject - \ | kubectl apply -f -<br/>
kubectl get deploy/usermanagement-l0.2 -o yaml | linkerd inject - \ | kubectl apply -f -<br/>

10. Install Control Plane for LinkerD on kube master<br/>
Steps: linkerd install config | kubectl apply -f -

11. Install ConfigMap for LinkerD on kube master<br/>
https://github.com/airavata-courses/RandomError/commit/4bf392e336505f3d799091004e5867863be55293<br/>
Apply the YAML file on kube master<br/>
https://github.com/airavata-courses/RandomError/commit/b2b93286581b5da74ca0c9748c326cd7785e02c1

## Sairaj: (saigaonk@iu.edu)

### Tasks performed with git commits.:
#### Install Linkerd:<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/80<br/>

#### Blue-Green Deployment:<br/>
1. Created Linkerd config files for Usermanagement and UI-API service.<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/82<br/>
https://github.com/airavata-courses/RandomError/commit/a2a6a6d5493ebf60b479cbb9599ede44b8bb2031<br/>
https://github.com/airavata-courses/RandomError/commit/373264f6e1daf6e64304da9d864ec0bf0a67908e<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/85<br/>
https://github.com/airavata-courses/RandomError/commit/5fa6331402db0e1b42930c862b71d6c0e2c7cb87<br/>
https://github.com/airavata-courses/RandomError/commit/687e3d7e1e56d98bb85e94f163281ca0c50be2d6<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/89<br/>
https://github.com/airavata-courses/RandomError/commit/ff0b2e6e79ee2d16c609f31a5755d4a574e73c1e<br/>
https://github.com/airavata-courses/RandomError/commit/a22bad80e2ab861b9b61437a8868ada14ce4ba83<br/>
https://github.com/airavata-courses/RandomError/commit/8c7462c810f712dd72f0df68eb3c505ce89c7fcc<br/>
https://github.com/airavata-courses/RandomError/commit/a11fba581462feae983ba88294da7119d7161db8<br/>

2. Deploy microservices on Kubernetes and Linkerd Injection.<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/93<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/94<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/95<br/>
https://github.com/airavata-courses/RandomError/commit/4bf392e336505f3d799091004e5867863be55293<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/66<br/>
https://github.com/airavata-courses/RandomError/commit/d87aa6709a80f9d59387c7ebce004f33aef20d0a<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/88<br/>

3. JMeter Load Testing.<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/86<br/>
https://github.com/airavata-courses/RandomError/commit/a5088424c3bd53561e4df8a295e6a205effc527c<br/>
https://github.com/airavata-courses/RandomError/commit/4051e1ab4f996170de38773d8ef089f921d32845<br/>
https://github.com/airavata-courses/RandomError/commit/024615ce78a3c5479cc9e39c90391fb1f11fe8a9<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/97<br/>
https://github.com/airavata-courses/RandomError/commit/2dd35d689530663fc7d44fb15fe1062aa9c23786<br/>
https://github.com/airavata-courses/RandomError/commit/d00ee9647bc7636bb1ec47038e9ba11af024fa1d<br/>
https://github.com/airavata-courses/RandomError/commit/87a9df3cbf7e80ac91ca6d1ee80a89902f93fc1e<br/>
https://github.com/airavata-courses/RandomError/commit/96234b3732f1a8b1062368f3f269f44fc9fc6190<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/99<br/>
https://github.com/airavata-courses/RandomError/commit/cce8a0d0a02cfa8c18fd27eef0f9f16b44f765a6<br/>
https://github.com/airavata-courses/RandomError/commit/15452ec6b6b30f9bac1fa8cfaea9734e497cd890<br/>
https://github.com/airavata-courses/RandomError/commit/663ba8da6f98f57d6e384f46e1249a2dfc7d4804<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/70<br/>

4. Documentation.<br/>
Issue: https://github.com/airavata-courses/RandomError/issues/92<br/>


## Ashlesha Shinde:(adshinde@iu.edu)
### Tasks performed with git commits.: 
#### Install Istio:
Issue: https://github.com/airavata-courses/RandomError/issues/72

#### Blue-Green Deployment: 
Issue: https://github.com/airavata-courses/RandomError/issues/45
1. Created and set up a standard for versioning services deployments. 
https://github.com/airavata-courses/RandomError/commit/c8697977c2f04e0d3016b17b02a796c2ee6e6931
https://github.com/airavata-courses/RandomError/commit/d7633d9990eb057a616e4c274e0ef954c25ccdf6
https://github.com/airavata-courses/RandomError/commit/680dc6750adc461c8fab59247e3bb6b7f1729834

2. Change docker-compose file, Jenkinsfile and config.yaml files of each service to incorporate versions.
https://github.com/airavata-courses/RandomError/commit/87b9762e1871bc8111783ba8d21411b20c256135
https://github.com/airavata-courses/RandomError/commit/31037aedada19b9288e59251a1e1cf12ba418910
https://github.com/airavata-courses/RandomError/commit/da87a670e9afb8aa2d24b95ac6f88568cf63f4ae
https://github.com/airavata-courses/RandomError/commit/d7633d9990eb057a616e4c274e0ef954c25ccdf6
https://github.com/airavata-courses/RandomError/commit/ceb82f4e4ccd71baeb4f8a037b9d8d4285479df8
https://github.com/airavata-courses/RandomError/commit/e73a8b53c976744b8b6aaa2d7134d7ecda5a8197
https://github.com/airavata-courses/RandomError/commit/ceb82f4e4ccd71baeb4f8a037b9d8d4285479df8
https://github.com/airavata-courses/RandomError/commit/fdc31c7512ed5d53c3bb41dc7c5377f219af35d8

3. Created Istio gateways to manage routing to different versions of each service.
https://github.com/airavata-courses/RandomError/commit/97cc7f390076f505b593ff17ca28c1c60b6fdbbf

4. Created DestinationRules for the gateways.
https://github.com/airavata-courses/RandomError/commit/97cc7f390076f505b593ff17ca28c1c60b6fdbbf

5. Created VirtualServiceRules for the gateways.
https://github.com/airavata-courses/RandomError/commit/97cc7f390076f505b593ff17ca28c1c60b6fdbbf

6. Deployed multiple versions of a service.
https://github.com/airavata-courses/RandomError/commit/a41a78e3472486a50259b2c459662c79925771e1
https://github.com/airavata-courses/RandomError/commit/3bf5666a4525c01e05fb4cbfa42bfa6eba0345ef
https://github.com/airavata-courses/RandomError/commit/60c9d9c6a4bbe2fb2e2d6d0ce0f5d40ebb744943
https://github.com/airavata-courses/RandomError/commit/072a99572861b4ae5276cfc69ae6d1cddd13aa48
https://github.com/airavata-courses/RandomError/commit/86031401ad276184f1c52b9598bf14dc61fdd9f8
https://github.com/airavata-courses/RandomError/commit/37b10641ec5173c146a4434f4052f775197fe0c1

7. Routed traffic between the versions using the Istio gateway.
kubectl apply -f app-gateway.yaml

8. Tested Blue-Green Deployment. 
https://github.com/airavata-courses/RandomError/commit/4f8e7dd456da2b0b5aa1276f6b0be97518ab52d9
https://github.com/airavata-courses/RandomError/commit/5c1c95f489862d1bb586814a36342a0744008118
https://github.com/airavata-courses/RandomError/commit/8690444a690d6442c6b83296a274323c4ab59f15

#### LoadBalancing: 
Issue: https://github.com/airavata-courses/RandomError/issues/98
1. Create a gateway to handle load balancing.
https://github.com/airavata-courses/RandomError/commit/d87aa6709a80f9d59387c7ebce004f33aef20d0a

2. Create destination rules with load balancing specifications for the gateway.
https://github.com/airavata-courses/RandomError/commit/d87aa6709a80f9d59387c7ebce004f33aef20d0a

3. Set Istio INGRESS_HOST and INGERSS_PORT.
export INGRESS_HOST=149.165.170.111
export INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="http2")].nodePort}')

4. Update the the service type to LoadBalancer.
https://github.com/airavata-courses/RandomError/commit/f988a4762b4c31aaa8169ec7c747d0d8d85d4399


