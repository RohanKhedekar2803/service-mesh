Service Mesh Demo Apps – Overview

Apps Used:

httpbin – a simple HTTP service used to respond to requests and test connectivity.
curl – a lightweight client pod used to send requests to httpbin pods across namespaces.

Purpose in Demo:

Together, curl and httpbin simulate inter-service communication in a Kubernetes cluster.
Allows testing traffic flow with and without mTLS, across different namespaces (foo, bar, legacy).
