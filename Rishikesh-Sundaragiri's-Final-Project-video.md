# Overview

This page provides an overview of Rishikesh contribution to the AESD Final Project - Wireless Image Transfer System. It is a solo project done by Rishikesh.

# Video Outline 

Demo video link : [Youtube](https://youtu.be/y29NW1MhrTs?si=mh7NmWP8k3aQYuSJ)

The video demonstrates:

* Project Overview
* Project Block Diagram
* Project Contribution
* Hardware Setup
* Testing and Demonstration

# Challenges

1) The initial challenge I encountered was setting up the Buildroot image on a Raspberry Pi 4. The reference material was intended for Raspberry Pi 3, causing issues when running "./build.sh" on the Pi 4. Seeking assistance from TA-Chinmay and Dan, I identified the relevant packages and switched my development environment from the Raspberry Pi to a virtual machine on my laptop, ultimately overcoming the challenge.

2) The second challenge arose during attempts to transfer frames between my server and client. Connectivity problems emerged when both devices were on the campus Wi-Fi (CU Wifi), likely due to network firewall policies. This configuration hindered the successful transmission of frames. However, by switching both the server and client to my personal hotspot, I resolved the issue, and data transfer commenced as expected.

3) The next challenge was an oversight in verifying whether the received bytes from the server matched the expected amount. Before implementing this check, I was directly dumping frames without ensuring the complete reception of data. Consequently, partially received frames were dumped, resulting in images that were half-clear and half-corrupted. To address this issue, I introduced a while loop to validate the reception of all expected bytes before proceeding to dump the complete image.

# Lessons Learned

In this project, I picked up some crucial skills:

1. Creating Buildroot images tailored for Raspberry Pi.
2. Connecting the camera and crafting V4L2 code for interaction with the Raspi.
3. Activating WiFi and incorporating packages for Raspberry Pi using Buildroot.
4. Delving into socket programming on hardware, particularly the Raspi.
5. Utilizing the open-source community to troubleshoot Linux and Buildroot issues.


