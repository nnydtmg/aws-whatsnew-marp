# Amazon EC2 at the edge がゲート付きプレビューで利用可能に

AWS announces gated preview of Amazon EC2 at the edge

**カテゴリ:** What's New
**公開日:** 2026-11-29T16:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/announces-amazon-ec2-at-the-edge-preview/)

このページでは、AWS What's Newで発表された「AWS announces gated preview of Amazon EC2 at the edge」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWSはAmazon EC2 at the edgeのゲート付きプレビューを発表し、エッジで高性能な仮想ネットワークを実行できるようになりました。AWSネットワークのエッジで独自のVirtual Edge NetworkとM8iden-edgeインスタンスを実行でき、ルーティングの完全な制御とパケット処理性能を提供します。本機能は、コンテンツ配信・リアルタイム通信・ネットワークセキュリティ・通信/5G仮想機能などのエッジアプリケーションを運用し、自己管理型コロケーションを置き換えたいお客様に適しています。

## このアップデートで何が変わったか

Use cases:
- Deliver large files such as software updates, AI models, and datasets from instances with local NVMe SSD
- Power real-time communication (voice, video, WebRTC) closer to users
- Terminate high-throughput tunnels (SD-WAN gateways, VPN relays, multicloud gateways)
- Protect and inspect user traffic (DDoS scrubbing, WAF, secure access services)
- Content delivery, network security, telco/5G virtual functions

## 対象ユーザー

AWS announces gated preview of Amazon EC2 at the edge. Amazon EC2 at the edge lets customers run their own virtual edge network and M8iden-edge instances at locations at the edge of the AWS network, delivering routing control and packet performance for network-intensive workloads.

## 活用シーン

Use cases:
- Deliver large files such as software updates, AI models, and datasets from instances with local NVMe SSD
- Power real-time communication (voice, video, WebRTC) closer to users
- Terminate high-throughput tunnels (SD-WAN gateways, VPN relays, multicloud gateways)
- Protect and inspect us

## 詳細

AWS announces gated preview of Amazon EC2 at the edge. Amazon EC2 at the edge lets customers run their own virtual edge network and M8iden-edge instances at locations at the edge of the AWS network, delivering routing control and packet performance for network-intensive workloads.

Previously, customers running edge applications for content delivery, real-time communication, network security, and telco/5G virtual functions relied on self-managed colocation facilities, which require operational complexity and significant expense. Customers can now run their own virtual edge network with full control of routing and traffic engineering, and launch packets-per-second optimized Amazon EC2 instances that deliver millisecond latency to end users.

Key capabilities:
- Virtual Edge Network: Create a virtual edge network in each edge location, similar to creating an Amazon VPC in an AWS Region. Each instance belongs to two networks: edge network interfaces sit in an edge subnet of the virtual edge network, and elastic network interface sits in a subnet of the VPC in an AWS Availability Zone or AWS Local Zone.
- Dual-network architecture: High-volume data plane traffic to the internet, other clouds, and AWS services flows through the edge gateway. Low-volume management traffic uses the VPC.
- M8iden-edge instances: Purpose-built for packet processing. Powered by custom sixth-generation Intel Xeon Scalable processors and sixth-generation AWS Nitro System. Deliver 67% higher packets per second (PPS) per network card than comparable x86-based Amazon EC2 instances. Deliver line rate on internet mix (IMIX) traffic. Available in 2xlarge, 4xlarge, 8xlarge, and 16xlarge sizes. Run on Amazon EC2 Dedicated Hosts with low-latency local NVMe SSD storage. Work with Amazon EKS at preview.
- Edge network interfaces: Attach directly to the network at edge locations, operate stateless with no connection tracking, raising packet rate per instance.
- Advanced routing: BGP dynamic routing, ECMP load-balancing, sub-second failover via Bidirectional Forwarding Detection (BFD). BYOIP and BYOASN supported.
- Terabit-scale connectivity and millisecond latency to end users.
- Launch and manage with AWS Management Console, AWS CLI, and Amazon EC2 APIs.

Benefits:
- Run closer to users at locations where AWS maintains dense peering with ISPs and carrier networks
- Lower costs by replacing self-managed PoPs, peering routers, and security appliances; eliminate colocation contracts, hardware refresh cycles, and bare-metal management
- Handle more traffic per instance with line-rate IMIX performance
- Full control of internet presence with BGP, ECMP, BYOIP, BYOASN
- Add locations in a few clicks instead of colocation build-out
- Reduced data transfer cost by operating closer to users

Use cases:
- Deliver large files such as software updates, AI models, and datasets from instances with local NVMe SSD
- Power real-time communication (voice, video, WebRTC) closer to users
- Terminate high-throughput tunnels (SD-WAN gateways, VPN relays, multicloud gateways)
- Protect and inspect user traffic (DDoS scrubbing, WAF, secure access services)
- Content delivery, network security, telco/5G virtual functions

Availability: Gated preview in 4 locations - two in the US (Virginia, San Francisco), one in EU (Dublin), and one in APAC (Singapore). Additional locations coming soon: New York, Chicago, Frankfurt, Miami.

Pricing: Pay for instances and edge data transfer separately. Instance pricing follows per-hour Amazon EC2 model and varies by edge location. Edge data transfer uses a fixed monthly rate per 10 Gbps of capacity instead of a per-GB rate.

Customers: Hugging Face (CDN for AI model downloads with BGP routing and anycast), Cisco (real-time communications including video conferencing).

Product page: https://aws.amazon.com/ec2/edge/
Request access: https://pages.awscloud.com/ec2-at-the-edge-preview.html

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/11/announces-amazon-ec2-at-the-edge-preview/)