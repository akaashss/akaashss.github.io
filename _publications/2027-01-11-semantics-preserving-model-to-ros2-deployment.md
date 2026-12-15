---
title: "Semantics-Preserving Model-to-ROS2 Deployment of Formally Verified Cooperative Robot Systems"
collection: publications
category: conferences
permalink: /publication/2027-01-11-semantics-preserving-model-to-ros2-deployment/
excerpt: "A semantics-preserving CSP-to-ROS 2 deployment approach using a Non-Blocking Stop-and-Wait ARQ protocol to ensure reliable synchronization in cooperative robotic systems, validated on physical robots."
date: 2027-01-11
venue: 'IEEE/SICE International Symposium on System Integration (SII)'
authors: "Akaash Sivakumar Sangeetha, Nobuhiko Miyamoto and Noriaki Ando"
links: false
share: false

[//]: # slidesurl: ''
[//]: # paperurl: ''
[//]: # bibtexurl: ''
[//]: # citation: ''
---

The paper is being presented at the **2027 IEEE/SICE International Symposium on System Integration (SII 2027)**, held from **January 11–14, 2027**, in Kobe, Japan.

### Authors

**Akaash Sivakumar Sangeetha**, Nobuhiko Miyamoto, and Noriaki Ando.

<!--

### Abstract

Formal verification establishes the correctness of robot coordination logic at the model level, but this correctness is not automatically preserved once the model is deployed on a robot middleware framework.

This paper presents a semantics-preserving approach for deploying CSP-verified cooperative robot systems on ROS 2. Rather than extending the formal model to accommodate middleware behavior, which increases state-space complexity, we adapt the implementation framework so that a verified model can be transferred with minimal transformation.

We first identify a concrete semantic mismatch: ROS 2 topic communication is inherently non-blocking and delivers messages through a finite history queue, so a publisher never waits for its subscriber to consume an event, whereas a CSP channel assumes a synchronous handshake. Consequently, a discrete synchronization event can be silently displaced by continuous velocity commands published at 10 Hz, leaving the two robots permanently desynchronized and violating the event semantics under which the CSP model was verified.

We then propose **ReliableProxyPublisher** and **ReliableProxySubscriber**, which apply a Non-Blocking Stop-and-Wait ARQ (Automatic Repeat Request) protocol to discrete coordination events while leaving continuous data unacknowledged.

Experiments on two Raspberry Pi Mouse V3 platforms confirm that discrete events are processed in the order assumed by the CSP model and enable successful cooperative transport on the physical system.

-->
