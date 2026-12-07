## Constraints

From the given information, i can start by listing the constraint that apply to the network : 

 - 20 ground stations across the globe. This means it would be expensive to run dediacted links between all stations and the cloud provider. We need to work over Internet.

 - Traffic operates mainly between the stations and the cloud, with not much traffic between the stations expected. This means a full mesh solution would be overkill.

 - Clients can be government entities. In this way, additional regulations applies, and cryptographic algortihms choice are therefore reduced. Wireguard uses ChaCha20, which is not validated by the FIPS 140. This means high security US clients might be excluded from the business. 

 - 2 cloud region with two different providers. 

## Architecture Diagram

 In this way, I built the following architecture diagram.

![image](/Part%201/Architecture%20schema.jpg)

 The 2 cloud region are located in different cloud providers. They both host an SD-WAN hub and handles Workload. Moreover, Then have link monitoring (with prometheus - Grafana for exemple) in an active-passive configuration.

Cloud tenants are connected via over IPsec, which has acceptable cryptographuc suites that are accepted everywhere. 

Each Ground stations is connected to the cloud with 2 internet connection, and has a tunnel to both SD-WAN hubs. The closest hub is set as the active IPsec Tunnel, and the second one as a standby. In the event of the failure of the active tunnel or cloud region, the standby tunnel absorbs the loads. 

In the event of both tunnel failing at the same time, data is stored locally at the station and retransmitted when on of the tunnel goes back on.

### Addressing plan

The chosen addressing plan is the following : 

 - 10.10.0.0/16 for cloud region A
 - 10.20.0.0/16 for cloud region B
 - 10.31+N.0.0/16 for Ground station N

This allows for the number of stations to increase to up to 224 stations. If more stations might be installed, we can think about allocating a /22 to each station, limiting the number of internal devices to 1024, which should still be enough.

### Monitoring

Link monitoring can be done using solution such as BFP, which sends small packets birectionnaly over the network to detect failure almost instantly. Failures are then reported on Prometheus/Grafana, which sends alerts to the team. 

