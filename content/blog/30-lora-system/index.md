+++
title = "Building an Off-Grid LoRa Communication System: Decentralized Meshtastic Network"
description = "How to build an independent LoRa-based Meshtastic network for off-grid communication. A practical backup system for sending messages when mobile networks and the internet are unavailable."
date = 2026-12-02
type = "article"
path = "building-an-off-grid-lora-communication-system-independent-meshtastic-network"

[extra]
image = "images/lora-system.jpeg"

[taxonomies]
tags = ["resilience-and-preparedness", "security-and-privacy", "tutorial"]
+++

## Introduction:

Being prepared, self-sufficient, and independent is a good **starting point**. However, going with a lone-wolf approach is a poor (or rather, hard and energy-intensive) long-term strategy. Any lasting solution or improvement requires **cooperation**, the ability to divide work among several people, and a plan of action. This is why the **ability (and the means) to communicate** is absolutely essential.

*Once we have the absolute basics of self-sufficiency covered - generating and storing energy - our next step is to establish communication with other people.*

---

Just like with electricity, we tend to take communication for granted. We see it as something simple and always available, whether we use a mobile phone or a computer for calls, video calls, or messages on social media. Every now and then, an outage at a mobile operator or social network catches us off guard. And even if it lasts only a few hours, it seriously affects our ability to get in touch with other people. 

If a similar outage were to affect the **entire infrastructure** (e.g. both the mobile operator and the internet), we would be completely unprepared, helpless, and thrown straight back into the Middle Ages. We could only talk to people standing right in front of us. Any attempt to arrange something over a longer distance would require a trip, hoping the person would be there, and possibly asking around with the help of their neighbours.

So let's build our own **emergency communication system**. We want it to be low-maintenance, resilient, secure/encrypted, and independent of external infrastructure. Such a system can serve as a **backup option** for a family, community, or business. It can even provide an additional backup communication channel for government agencies and institutions (firefighters, police, military, hospitals, etc.). 

**Mission:**

* A backup system for basic communication.

* Our system can be combined with a solar power system - see the previous article about building a [DIY Off-Grid SELV Power System](/building-a-diy-off-grid-power-system-a-zero-cloud-emergency-backup).

* The system can be expanded further as needed.

| Glossary | Description |
|---|---|
| **Mesh network** | Each node in the network receives, sends, and, when needed, forwards messages. |
| **Node (central/backbone)** | Receives and sends messages, helps forward messages across the network, and acts as a static element that improves coverage and communication with other nodes. |
| **Node (member/client)** | Receives and sends messages and helps forward messages across the network. |
| **LoRa** | Wireless radio data transmission over long distances (approx. 2–10 km). |
| **Antenna** | Used to transmit and receive radio waves. |
| **868 MHz frequency band** | An ultra-high frequency (UHF) band available for public use in Europe. It is ideal for field use because only a short antenna is needed on the nodes. |
| **dBi** | A measure of how strongly an antenna can focus its signal in a particular direction (omnidirectional antennas have lower gain, while directional antennas have higher gain). |
| **AES-256 encryption** | An encryption standard needed to maintain privacy when sending messages over radio transmissions (which are otherwise freely accessible). |

## I. Building the Off-Grid System and Choosing the Components

For our system, we will use a low-power network based on **Meshtastic**, which uses **LoRa** radio technology and fully meets our requirements. It is an off-grid, decentralised network for encrypted text and data communication, independent of mobile operators, the internet, SIM cards, or central servers. We will use the licence-free 868 MHz frequency band (in the EU). The system itself will operate as a **mesh network**.

We need only three components and some software to build a functional communication system:

1. **Central node (stationary)**
2. **Portable nodes**
3. **Mobile phone and Meshtastic software (open source – free)**

### 0. How a Mesh Network Works

The basic idea is a number of devices (called **nodes**) equipped with the appropriate **Meshtastic** software and communicating with each other over radio frequencies. Communication between nodes is possible only within radio range. A clear line of sight is ideal, because any obstacles (walls, trees, etc.) significantly reduce the range. Nodes can be portable or stationary. Each node is powered by its own battery. We can use our existing **SELV system** to recharge them.

*Note: This system is designed only for short **text messages**, GPS coordinates, and SOS signals. LoRa technology does not support the transmission of photos or voice.*

### 1. The "Central" Node

Within a mesh network, the central node is no different from portable nodes. In other words, it can do exactly the same as any other node (receive and send messages), and technically speaking, it is not required to create or operate the network.

Its role, if we include it in our system, is different. It acts as a **fixed anchor point** - a node whose exact location we know. We therefore place it in an elevated position with good "visibility" and, consequently, good radio coverage of the surrounding area. A central node placed high on a roof, tree, or hill creates an **umbrella of coverage** over the nearby area. 

This significantly improves the range and performance of our communication system. It will therefore have a better-quality antenna and will be connected to an independent power source.

There are several very good options for a central node e.g.:

* **RAK WisBlock**
* **Heltec Mesh Node T114**

RAK WisBlock has a modular design and low power consumption. Heltec has a compact design and is easier to set up. Both support connection to solar power.

### 2. Portable Nodes

A portable (also known as a client) node works in the standard way: it is part of the network and allows users to receive and send messages. Its main purpose is **mobility**. 

This means we prioritise a smaller size, a shorter antenna, and physical **durability**. The trade-off is a smaller battery capacity and shorter radio range. Given how these devices will be used, price and "replaceability" also become more important.

Good options for portable nodes are e.g.:

* **Heltec LoRa 32 V3**
* **LilyGO T-Beam**
* **LilyGO T-Echo**

Heltec offers a very good price-value ratio. LilyGO offers longer battery life for practical everyday use.

### 3. Mobile Phone and Meshtastic Software

Once our nodes are ready, we need to install the software. Using a computer, we upload the appropriate [firmware](https://flasher.meshtastic.org/) to each node, depending on the device.

Next, we need to configure the nodes. We download the [Meshtastic app](https://meshtastic.org/downloads/):

1. To our computer
2. Or to a mobile phone (Android or Apple)

We then pair the app with each node and **configure** it:

* Node name (identification)
* Region
* Channel (our AES-256 encrypted space)
* Encryption key (PSK)
* Device/node role

Once configured, the nodes are ready to use. Each user will need a **mobile phone** with the **Meshtastic app** installed. They then switch on their node and connect to it via Bluetooth.

In our system, the mobile phone acts as a **terminal** - it is used to read and write messages. The node itself handles sending and receiving them. When sending a message, we can either send it to "everyone" (i.e. across our entire network) or as a DM (to a selected node). The mesh system automatically informs us whether a message has been delivered by means of an ACK delivery confirmation (from the recipient or to our network). We therefore need neither a mobile operator nor the internet. All we need is a basic physical device with Bluetooth.

*Note: Be aware that a mesh network **does not store messages**. If the recipient is out of range (outside the signal area, or with a dead node or mobile phone), they will not receive the message. If the sender is outside the network's range, the message will not be sent.*

*Note: Encryption protects the content of our communication, but it does not hide the existence of radio transmissions or the communication metadata itself.*

## II. Connecting and Securing the System

The stationary node can be powered by its own **standalone solar system**. Since this is a small, low-voltage device with short cable runs, we can do without an external solar charge controller, DC/DC converter, and DC circuit breakers.

**Wiring and power supply:**

* For short cable runs, we will use stranded copper wires with a cross-section of approx. 0.5 mm².

* We must observe the correct polarity and the maximum permitted solar input voltage of 5–6.5 V.

* We must also check the solar panel's maximum open-circuit voltage (Voc).

* Outdoor wiring must have UV-resistant insulation and waterproof cable glands.

* We must protect the battery against frost; Li-Ion cells cannot be charged at temperatures below 0 °C.

**Circuit breakers (fuses):**

* We will place a simple 1A fuse on our battery's positive wire, as close to the battery as possible (approx. 10–20 cm).

* The fuse protects the wiring against the consequences of a short circuit. It does not replace the battery's protection circuit (BMS/PCM).

**Installation and enclosure:**

* We will place the central node and battery in an IP67-rated enclosure (protection against the elements, rain, and snow).

## III. Assembling the LoRa System

For our communication system, given its purpose (a simple backup and emergency solution), the ideal combination is a **Heltec Mesh Node T114** LoRa board with solar charging, used as the central stationary node.

For individual portable nodes, we will choose the compact and inexpensive **Heltec LoRa 32 V3**.

*LoRa System Schema:*

![LoRa System Schema](images/diy-lora-system-schema.svg)

### 1. Energy Source (Solar Panel, Approx. 5–10 W, 5 V Output)

A solar panel with a two-wire cable.
We connect the panel to the dedicated two-pin SH 1.25 solar connector on the Heltec Mesh Node.

*Note: The T114 solar input supports a voltage of 5–6.5 V. The recommended panel voltage is approximately 5 V. The maximum open-circuit voltage (Voc) must not exceed 6.5 V.*

### 2. Central Node and Charge Management (Heltec Mesh Node T114)

We connect the solar panel to the SH 1.25 solar connector.

We connect the battery to the separate two-pin SH 1.25 battery connector.

We connect an 868 MHz LoRa antenna. We can use the supplied antenna or an external omnidirectional antenna (3–5 dBi) with a suitable cable and IPEX 1.0 connector.

We upload the Meshtastic firmware and configure the device in the Meshtastic app.

*Note: Never switch on the central node without an antenna securely connected! Operating without an antenna load can damage the device.*

### 3. Energy Storage (Li-Ion/LiPo Battery, 3.7 V, Approx. 15 Ah)

We use a battery with a BMS/PCM protection circuit.

We connect the battery's positive wire to the node through a fuse and into the battery connector (SH 1.25).

The battery must be able to handle the device's current draw and the charging current from the solar circuit.

Finally we ensure protection against charging at temperatures below 0 °C.

### 4. Portable Communication Nodes (Heltec LoRa 32 V3)

We upload the Meshtastic firmware and configure the device in the Meshtastic app.

**Configuration in the Meshtastic app:**

* **Set** the node for stationary operation (CLIENT_BASE) or as a portable node (CLIENT).

* Enter the appropriate **region** (e.g. EU868 for the EU).

* Create a **channel** and generate a new access **PSK key**.

* **Pair** each node via Bluetooth with the user's mobile phone.

* **Verify** that all nodes can both send and receive messages.

*Note: The PSK must be stored securely. Without it, you cannot add new nodes to the private channel.*

## IV. LoRa Communication System: Performance and Runtime

With a **15 Ah Li-Ion battery** (3.7 V) for the central node, we have a total energy capacity of approximately 55.5 Wh. Assuming 70% usable capacity, we can work with approximately 39 Wh of available energy.

**Actual power consumption and battery runtime (0% solar input):**

* **Central node:** using a working estimate of 40 mA average current draw (0.148 W), it will run for approximately 11 days.

* **One week of operation:** consumes approximately 24.9 Wh, leaving a reserve of approximately 14 Wh.

### Example: Critical Scenario (No Sun)

Continuous operation of the stationary node at the average current draw of 40 mA.

**Result:** 

A 15 Ah battery will keep the central node running for approximately one week without sunlight, with roughly one-third of its usable capacity remaining as a reserve.

*Note: This calculation is based on an estimated current draw of approximately 40 mA, meaning a network with relatively low traffic and a smaller number of nodes (approx. 4–6).*

Individual mobile nodes have higher power consumption. With all-day use, they usually need to be recharged every day (via USB-C) - for example, from a power bank, portable solar charger, or our [Emergency SELV System](/building-a-diy-off-grid-power-system-a-zero-cloud-emergency-backup).

## V. Other Ways to Build and Use a LoRa Communication System

Of course, a communication system can be built and used in different ways, not just the one shown here.

For example, we can start with the absolute minimum setup: portable nodes only. The advantage is that we only need to deal with simple assembly and Meshtastic configuration. After that, we can go straight to active operation and use. The only thing we need to take care of is recharging. The cost of these small nodes is also significantly lower.

Another option is to "save" the equipment needed to build a separate power supply for the central node and connect it to our **Emergency SELV system** instead. However, this creates a **SPOF** (Single Point of Failure): if the SELV system runs into problems, we lose both the ability to recharge the node and our communication.

We can also address one of the weaknesses of LoRa and Meshtastic - losing messages when a recipient is unavailable - by adding **Store & Forward** modules, which allow messages to be stored and accessed later. On the other hand, this requires additional investment and an expansion of the existing system.

To extend battery life, we can also use our system intermittently. For example, we can switch it on only during predefined time windows or just a few times a day. This significantly extends the runtime of both nodes and mobile phones. However, it also requires coordination, be able to keep the track of time and a disciplined approach.

**My personal recommendation:** 

Start by experimenting and "playing around" with **portable nodes** only. You can do this just within your family, community, or business. It's also cheaper this way. 

Once you want something more reliable for crisis situations, it makes sense to add one or more stationary/central nodes. Each of them should then have its own independent solar power supply and a suitable battery.

If we already have our own small Emergency SELV system, let's keep it for what it does best: charging mobile phones, laptops, and now our **new companions** - personal portable nodes. :)

## VI. Conclusion: Ready and Prepared

We now have a backup **LoRa communication system**. Besides the satisfaction of experimenting and building something ourselves, we are also prepared for **emergency situations** when there is no mobile signal, the operator is down, or the internet is unavailable - and possibly all of these at once. The actual range of our mesh network depends on the number and placement of our active and cooperating nodes.

Our system is almost **maintenance-free**. All we need to do is keep the individual nodes running, checking them from time to time and recharging their batteries when needed. We can use solar power, power banks, or a regular USB chargers.

Of course, LoRa has its limitations, so we should treat it strictly as a backup solution, not as a full replacement for a mobile phone or computer. Nevertheless, this is a system that belongs to us. We know how it works and can actually use it. And that's no small achievement - good job! 

**P.S. Battery maintenance and long-term storage (for off-grid power supply of the central node):**

* Check the battery once every 3 months.

* For long-term storage, the ideal charge level is 40–60%.