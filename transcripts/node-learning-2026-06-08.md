# Node Learning & Collaborative Edge AI — Talk Transcript

## Session Details

- **Event**: Edge AI London 2026
- **Session**: https://london2026.edgeaifoundation.org/agenda/session/1863301
- **Speaker**: Eiman Kanjo — Visiting Professor, Department of Computing, Faculty of Engineering, Imperial College London
- **Date**: 8 June 2026

---

## Executive Summary

Eiman Kanjo presented a wide-ranging overview of TinyML, Edge AI, and collaborative node learning, grounded in over 20 years of research. The talk traced the evolution of TinyML from early European events to the current wave of decentralized, multi-agent systems. Core themes included:

1. **Contextual/Physical AI** — moving beyond language models to systems that ingest and reason over multi-modal sensory data (video, audio, movement, pollution).
2. **Model Compression** — aggressively reducing models to fit resource-constrained devices (≈1 MB memory), using traditional ML techniques and hardware accelerators.
3. **Continual & Adaptive Learning** — models that learn and adapt on-device, personalizing to users and environments while addressing catastrophic forgetting.
4. **Node Learning & Collaborative Learning** — decentralized systems where heterogeneous devices pool resources and complement each other's sensors to achieve tasks faster than any single device could.
5. **Real-World Applications** — disaster management, defense, healthcare, non-destructive testing, and green computing through the UK-funded B+ Network.

The Q&A focused on the critical trade-off: communication overhead in heterogeneous systems vs. the gains from collaboration.

---

## Key Insights

### TinyML & Edge AI Community
- The TinyML movement has grown across Europe: from **TinyMet** (first European event), through Amsterdam and Milan (with the Milan Prize), to London in 2026.
- Research in this area spans **over 20 years**, with recent work pushing Edge AI toward disaster management and defense applications.

### Contextual / Physical AI — The Next Frontier
- Physical AI is essentially **contextual AI** — the next evolution beyond language models.
- It involves ingesting **all sorts of data**: video, audio, human activity, movement, pollution readings, and more — not just text.
- This represents a fundamental shift from narrow, text-centric AI to systems that understand and act within their physical environment.

### Model Compression for Tiny Devices
- Devices with **~1 MB of memory** cannot run models with millions or billions of parameters.
- Aggressive model compression is essential: moving from **billion-parameter models to much smaller ones** using traditional ML techniques.
- Hardware **accelerators** on these devices are also advancing and play a key role.
- Published work demonstrates many compression techniques for resource-constrained deployment.

### Continual & Adaptive Learning
- **Personalized AI**: models can start from generic datasets and then adapt on-device to individual users using their own data — particularly valuable in healthcare for self-management.
- **Continual learning** enables models to retrain themselves (fully or partially) as they run — for example, a drone moving to a new area and adapting its model to the new environment.
- **Catastrophic forgetting** is a major challenge: as a model adapts to new data (e.g., in a long conversation), it risks losing previously learned knowledge — non-learning approaches attempt to address this.

### Node Learning — The Core Contribution
- **Federated Learning**: traditional approach where devices converge and average weights on a central server.
- **Distributed Learning**: devices interact with each other.
- **Collaborative (Node) Learning**: devices communicate and complement each other with potentially different types of intelligence — not just replicating the same model.

**Three benefits of collaborative node learning:**

1. **Resource Pooling** — individual devices may have 1–2 MB each, but collectively (e.g., 20 devices) they pool to ~100 MB — enough to run larger models distributed across the network.
2. **Sensor Complementarity** — one device has a camera, another has audio capture, another has a different sensor type. Together they build a richer understanding than any single device.
3. **Task Parallelism** — collaborative effort reduces task completion time. Example: searching for a missing person takes less time with more devices/people contributing.

**Dynamic Weighting**: the system starts by giving all agents equal weight, but adjusts dynamically — devices with more valuable states get higher weight, so the network learns which device is best for each particular task.

### Real-World Applications

- **Disaster Management & Defense**: decentralized systems coordinating robots, drones, and humans to save lives through message exchange.
- **Multi-View Object Recognition**: one device sees an object from one angle, another from a different angle — combined, they build a complete understanding.
- **Non-Destructive Testing (NDT)**: using audio from multiple devices to detect abnormalities in engines or aircraft components before takeoff.
- **Parallel Processing**: devices with multiple processors working together internally.
- **Human-Centric Design**: critical open question — who takes control, and how do we design systems where no single entity dominates?

### B+ Network — UK Government Funded Initiative
- Working with **green spaces** to embed green computing ideas.
- Partnerships with National Highways and broader community to bring innovation into the UK.
- Goal: grow the green computing community.

### Q&A — Communication Overhead

**Question**: What is the overhead necessary for devices to work together, especially with heterogeneous hardware/software? How do you manage the trade-off and decide whether collaboration is worth it?

**Answer**:
- This is an **open challenge** — not fully managed yet.
- Strategies to reduce overhead:
  - Keep models as **small as possible**.
  - Collaborate with the **wireless communication community** to design lighter protocols.
  - Avoid excessive messaging — keep the communication protocol itself lightweight.
  - Run models on **microcontrollers without operating systems** — minimal software overhead, with the model itself being the primary process.
- Even minor additions (e.g., switching on a screen) add significant overhead on these constrained devices.

---

## Organized Transcript

### Opening & TinyML History

> I remember attending the first European event. It was called TinyMet a few years ago. And then we had Amsterdam. We had the Milan Prize. And here we are in London. I was trying as much as possible to ask to have an event in London, saying we couldn't have very good weather compared to Milan. But what do I know? But I have to say, we had an event in Milan where it was raining a lot. And last year, it was very hot. So it's not that bad.

### 20 Years of Research — From TinyML to Disaster Management

> We've been working in this area for a long time, over 20 years. One of the latest efforts that we are working on is taking Edge AI and TinyML towards disaster management or even for defense and all sorts of applications where we need this type of heterogeneous system — interaction between robots on the ground, drones, humans — to save lives for example. That can happen just by exchanging regular messages. You need to come up with some kind of decentralized system.

### Contextual / Physical AI

> That's why I'm trying to build this idea of Node Learning. I talked about Contextual AI or basic computing, and when you talk about physical AI, you're really talking about contextual AI. And in my opinion, it's the next big thing — moving beyond language models towards inputting all sorts of data. It's not just about text. It's about video, audio, activities, movement, for example, pollution data — any sort of data that we can put our hands on that can be fed into the model.

### Model Compression

> Most of our work is focused on optimization. When you have this device that is tiny, small, has one megabyte or so, you really don't have the luxury of running billions or millions of parameters. So you have to try to compress that model as much as possible. If you check some of my papers or our papers, you'll find many of them trying to use traditional machine learning techniques — this order of moving from billions to much smaller. There are many things, and there are accelerators as I said — these devices are advanced.

### Personalized AI & Continual Learning

> These devices can be used in healthcare and personalized fashion and so on. There is a wide range of applications where Edge AI or Tiny AI can help in terms of personalization. In technical terms, it means that the model can adapt to that person. Beside using a generic dataset, we can take that model and make it learn adaptively on the device, taking some of the user's data and make it work for that person — which is great for self-management. That takes advantage of something called continual learning.

> You have adaptive AI — AI or models that can adapt, can change. Continuous learning is one part of what we do in order to make the model learn as it runs. It's on-device learning. So it retrains itself, either in full or part or the final. The idea is that you take a model that might have been trained, let's say from a drone point of view to run in a particular area, and then this drone moves to another area, and then it should be able to be retrained slightly to fit that new system.

### Catastrophic Forgetting

> But that comes with a cost. Because you might have noticed this with language models — when you are talking to your model, for example, you have a long conversation, you inputted something about it, your CV, your presentation at the beginning, after doing things locally... Non-learning tries to address that. It can start with one device that is continually learning to do devices updating each other.

### Federated vs Distributed vs Collaborative Learning

> You can see some of the differences between traditional federated learning, where you have to converge and average the weights on each server. Distributed learning, where you have devices that are interacting. But then you have collaborative learning, where the devices communicate with each other. They are not just trying to do one iteration. They have some kind of intelligence that might be different from the other one, and they complement each other. In a sense, you can imagine you have a processor that is big — cut it into four pieces, spread it around. It's still around the same AI model. From the user point of view, it should feel the same.

### Benefits of Node Learning

**Resource Pooling:**
> Each of those devices might have one megabyte, two megabytes. Collectively, we will have — let's say, we have 20 — we might have 100 megabytes together. That's a bigger resource than trying to run the model on one single device. So collectively, we might be able to run the model if we need to escape this space. So resource sharing, not just in terms of memory.

**Sensor Complementarity:**
> This device might have a camera. The other device might have an audio capture. Another device might have a different type of sensor. And they all, as you can see, work together to achieve a goal. There's no one responsible for this network. They all work together.

**Task Parallelism:**
> To find the missing person — if you have one person, it might take half an hour. If you have two people, it takes less. If you have three people, it's even less than this. So the idea is that if you bring all the efforts together, you'll be able to achieve the task faster, with less delay.

### Dynamic Weighting & Multi-Agent Coordination

> We have different agents with different modalities. It starts with giving them all the same weight, but then this device might have many valuable states — we give it less weight, and we keep adjusting so that the system itself knows which device, in this particular view, might be able to achieve best results for this particular task.

### Real-World Applications

**Multi-View Recognition:**
> One device looking at an object from one side and another from another side — this object is combined together, they can build the whole image and make sense of what this object is.

**Non-Destructive Testing (NDT):**
> Imagine you have a device, you have an engine, you have aircraft that need to be tested rapidly before it takes off. We've been working on using audio between multiple devices that are trying to make sense of, or to detect abnormality in that engine or device — to be able to be detected in time.

**Parallel Processing:**
> We also work on parallel processes — not just about parallel devices, but also the device itself might have many processors that work together to achieve the process.

### Human-Centric AI Design

> Taking into account that this requires testing lots of devices. It's not as easy as it sounds. Steps towards human-centric design as well. One of the issues that we face: who takes control? Or do we do it in different ways so that no one is in charge?

### B+ Network — Green Computing

> We have people because I said that when it's taken onboard, we have our B+ Network funded by the UK Government to work with green spaces and try to embed and come up with ideas for green computing. For example, if you have National Highways, we have a small internet talking to us. Hopefully, we are going to try to work with the garage community to bring the innovation of the garage into the UK and grow our community.

### Q&A Session

**Audience Question (Communication Overhead):**
> My question was around the overhead necessary for all these different devices to work together. We're hoping to gain the capabilities of joining them all, but ensuring there must be some overhead in communication management and so on, especially when we're talking about heterogeneous hardware and software. So how do you manage that trade-off and decide whether it's worth it?

**Speaker Response:**
> I'm not managing that at the moment. But it's a big thing that we need to care about. That's why we try to make the model as small as possible. We try to work with the wireless communication community to see if we can reduce the overhead of communication — so we don't keep sending messaging, or the protocol itself is not that heavy. We try at the moment to avoid doing so much software on the device — almost the whole microcontroller without operating system, without much happening other than the model itself. But you are right. For example, if you even switch on the screen...

---

*Transcript compiled from Edge AI London 2026 session — 8 June 2026*