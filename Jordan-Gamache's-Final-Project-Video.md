# Overview
This page provide's an overview of Jordan's contribution to the AESD Final Project.

# Video Outline
See [Final Project Video](https://drive.google.com/file/d/1FgxODE5iWyMP-rUJlhQBb8-wK-qMED2J/view?usp=sharing)

The video contains:
* An explanation of the Payload Data Transmit Protocol (PDTP) used in the project
* A walkthrough of how the buildroot image translates PDTP packets from binary to text
* A demonstration of real-time PDTP packet processing over Serial from the avionics flight computer

# Challenges
The most difficult challenges encountered during this project were:
- 1. Handling serial port communication and resource allocation in the buildroot (embedded environment). Additional buildroot configurations were necessary in order to support serial communication, which proved more difficult than I had originally estimated.
- 2. Management of serial port reads and file system writes simultaneously.

# Lessons Learned
The most important topics I learned from this project were:
* Clear planning made development of this project much easier to handle since tasks were broken down into phases with clear "blockers".
* When working with embedded systems, it's really helpful to have a way to test code in a "live" environment/on a host that doesn't require waiting for buildroot to generate a new image. This was instrumental to accelerating development of certain features as I could verify their functionality prior to building (and in some cases, also troubleshooting said build) and installing onto the embedded system.