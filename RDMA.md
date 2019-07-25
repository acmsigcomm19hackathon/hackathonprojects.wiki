### Introduction
  As an emerging high-speed network technology, RoCE network has been widely deployed in data centers to dramatically provide high throughput, ultra-low latency and lower CPU overhead. Many research works focus on RoCE-driven distributed system, transactions mechanisms and network protocol optimization in industry and academia. However, most RDMA applications can only guarantee high performance in resource-isolated environments. In a data center or cluster where multiple RDMA applications coexist, efficient and real-time network load measurement, monitoring and balancing from a global perspective for RDMA-enabled network is a big challenge to help to boost RoCE networking performance, efficiency, scalability, reliability, and so on. There is no doubt that the challenge mentioned above is an important topic in "Measuring and debugging real network systems".

### Sub-problems
Problem-1(Easy): Collect L1/L2 RoCE network information.
Problem-2(Advanced): RDMA-Enabled Traffic Generator for RDMA network experiments.
Problem-3(Hard): RDMA Packet based Sketch algorithm for Measurement.
