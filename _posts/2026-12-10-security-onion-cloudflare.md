---
layout: post
title: "A lightweight Security Onion collector over Cloudflare Zero Trust"
permalink: /security-onion-cloudflare/
tags: [security-onion, cloudflare, network-monitoring]
---

I wanted to update an older OpenVPN-based monitoring design for a small lab. The setup uses one Linux laptop connected to an authorized TAP or SPAN port and an existing Security Onion sensor for analysis.

## Keep the collector small

The laptop captures copies of network traffic on its monitoring interface. A separate uplink forwards those copies to the sensor. The original traffic continues along its normal path.

The original design used OpenVPN TAP bridging to carry Ethernet frames. In the updated design, VXLAN wraps those frames so they can travel over a routed private path through Cloudflare Zero Trust.

## Check what reaches the sensor

Being able to connect to the sensor's management interface tells me the management path works. The capture path needs its own checks. I want to see whether the sensor receives the expected frames, whether VLAN tags survive where needed, and whether packet size or loss affects the capture.

[Read the experimental lab guide](https://github.com/CAshad0w/SecurityOnion_with_Cloudflare)
