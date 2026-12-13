# Lab Title

<!--
Copy this file to docs/<category>/<N>-<slug>.md, replace the placeholders
(Lab Title, category/N-slug, node names...), and remove the comments and the
optional sections you don't need.

Optional author byline (only for labs written by other contributors):

By [Author Name](https://github.com/author)
{.author-byline }
-->

Introductory paragraph: what is the problem, and why should the reader care? The first paragraph is also used as the page description in llms.txt, so make it a self-contained summary of the lab exercise.

In this lab exercise, you'll ...

![Lab topology](topology-slug.png)

<!-- Use the following admonition for unfinished labs (in the "Upcoming" nav section)

!!! Tip
    This lab is still under development. Follow [blog.ipspace.net](https://blog.ipspace.net/) or [Ivan Pepelnjak on LinkedIn](https://www.linkedin.com/in/ivanpepelnjak/) to find out when it will be ready.
-->

<!-- Use the following admonition for challenge labs

!!! Expert
    This is an expert-level challenge lab. We'll give you guidelines, but you're mostly on your own.
-->

## Device Requirements

* Use [any _netlab_-supported device](https://netlab.tools/platforms/) for the router you'll be configuring.
* Use a device [supported by the _netlab_ IS-IS configuration module](https://netlab.tools/platforms/#platform-routing-support) for X1 and X2 (default: FRRouting virtual machines or containers).
* You can do automated lab validation when using FRRouting on the external routers.

<!-- Alternatives:

* Use any device [supported by the _netlab_ IS-IS configuration module](https://netlab.tools/platforms/#platform-routing-support) for the routers in your lab (default: FRRouting virtual machines or containers).
* Use any device supported by the _netlab_ [IS-IS](https://netlab.tools/module/isis/#platform-support) and [BFD](https://netlab.tools/module/bfd/) configuration modules for the routers in your lab.
* Use any device supported by the _netlab_ [IS-IS](https://netlab.tools/module/isis/#platform-support) and [Segment Routing](https://netlab.tools/module/sr-mpls/#platform-support) configuration modules for the routers in your lab.
* The hosts (H1 and H2) are Linux virtual machines or containers.
* You can do automated lab validation with FRRouting running on R1 and R2.
-->

## Starting the Lab

You can start the lab [on your own lab infrastructure](../1-setup.md) or in [GitHub Codespaces](https://github.com/codespaces/new/bgplab/isis) ([more details](https://bgplabs.net/4-codespaces/)):

* Change directory to `category/N-slug`
* Execute **netlab up**
* Log into your device (RTR) with **netlab connect rtr** and verify that the IP addresses are configured on all its interfaces.

You'll get a lab with IPv4 addresses configured on all interfaces and IS-IS routing configured on X1 and X2 but not RTR.

<!-- Use this tip for labs that need MPLS (SR-MPLS, TI-LFA, flex-algo)

!!! tip
    Use Arista EOS containers with GitHub Codespaces. You won't be able to load the kernel drivers needed by FRRouting or VyOS containers, and SR Linux containers need a license to run MPLS.
-->

<!-- Optional: describe the initial lab configuration when it's more than "IS-IS is running"

## Existing Device Configuration

When starting the lab, _netlab_ configures IPv4 addresses ([details](#addr)) and the IS-IS protocol on the lab routers.

| Node | IS-IS Area | System ID | IS type |
|------|-----------:|----------:|---------|
| x1 | 49.0001 | 0000.0000.0002 | level-2 |
| x2 | 49.0001 | 0000.0000.0003 | level-2 |
-->

<!-- Optional: show the problem the student has to solve

## The Problem

Demonstrate the problem with printouts from the lab devices:

Routes toward the loopback interface of X2 on X1 running FRRouting
{ .code-caption }
```
x1# show ip route 10.0.0.3
```
-->

## Configuration Tasks

Describe the configuration tasks, using generic commands (**router isis**, **is-type level-2-only**) when the configuration differs between devices.

!!! Tip
    Add hints and links to other lab exercises, for example: if you're using FRRouting on RTR, you might have to enable the IS-IS daemon first. You'll find more details in the [Configuring IS-IS on FRRouting](../basic/0-frrouting.md#daemon) lab.

## Validation

You can use the **netlab validate** command if you're using *netlab* release 1.8.4 or later and run FRRouting on the external routers. This is the printout you should get after completing the lab exercise:

![](validate-slug.png)

You should also do basic manual validation on your device:

* Inspect IS-IS adjacencies with a command similar to **show isis neighbors**. RTR should have level-2 adjacencies with X1 and X2; this is the printout you should get on FRRouting:

IS-IS neighbors (FRRouting)
{.code-caption}
```
rtr# show isis neighbor
```

**Next:** [Next Lab Title](N-slug.md)

<!-- Optional: background information, platform quirks, or a cheat sheet

## Background Information {#bg}

## Platform-Specific Behavior

## Cheating

If you're using Arista EOS, execute the **netlab config -l rtr cfg_name** command.
-->

## Reference Information

<!--
Create the tables with the 'netlab report' command after 'netlab create':

netlab report wiring.md            # Lab Wiring
netlab report addressing.md        # Lab Addressing
netlab report isis-nodes.md        # Optional: IS-IS parameters of lab devices
netlab report isis-interfaces.md   # Optional: IS-IS interface parameters

Run 'netlab show reports' to get the list of available reports.
-->

### Lab Wiring

| Origin Device | Origin Port | Destination Device | Destination Port |
|---------------|-------------|--------------------|------------------|
| rtr | Ethernet1 | x1 | eth1 |
| rtr | Ethernet2 | x2 | eth1 |

**Note:** The interface names depend on the devices you use in the lab. The printout was generated with Arista EOS running on RTR and FRRouting running on X1 and X2.

### Lab Addressing {#addr}

| Node/Interface | IPv4 Address | IPv6 Address | Description |
|----------------|-------------:|-------------:|-------------|
| **rtr** |  10.0.0.1/32 |  | Loopback |
| Ethernet1 | 10.1.0.1/30 |  | rtr -> x1 |
| Ethernet2 | 10.1.0.5/30 |  | rtr -> x2 |
| **x1** |  10.0.0.2/32 |  | Loopback |
| eth1 | 10.1.0.2/30 |  | x1 -> rtr |
| **x2** |  10.0.0.3/32 |  | Loopback |
| eth1 | 10.1.0.6/30 |  | x2 -> rtr |
