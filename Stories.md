# User Stories, Interfaces, and Workflows, Oh My!

Before we invest too deeply in the architecture of the current system, I want us to take a moment and think through workflows from a user-centered perspective.

Q: Is this going to be a scrum thing? You said "user stories", *shudder*.

A: Sort of, but not really. I am using "Agile words" to ensure what we are producing matches the people we envision using it, even if that includes ourselves.

## Users?

In this context "users" are obviously not the average product or service consumer from the general public, but instead these roles in the neuromorphic processing community. It's important to note that these are rough generalizations, and that many individuals will not neatly fit into a single category. Indeed, most of our repository contributors rely on extensive background in many of the skills to provide this tool for the more focused or novice users.

### Hobbyist/Student

These are the baseline users, with the lowest skill floor but also potentially the highest range of proficiency in various skills.

These users have the following general characteristics.

- Some software experience (Python, C++)
- Some hardware experience (Raspberry Pi, Arduino, breadboards)
- General, half-hour-presentation-level understanding of SNNs (neuron, synapse, and network behavior)
- Interest in fields for application, or perhaps some knowledge and experience in a certain area
- Access to affordable development boards (Basys3, PYNQ-Z2, DE0-Nano, DE10-Nano, PolarFire SoC Discovery, iCEBreaker, etc.)

The typical primary goal of these users: **explore and gain practical experience with the technology, perhaps through integration in a hobby or class project where time and expense are limited**.

### Researcher/SME

These are the users with expertise and foundational knowledge, either in neuromorphic computing, or the domain(s) in which they wish to apply the technology.

These users have the following general characteristics.

- Similar software experience as the hobbyist/student, but perhaps more advanced, especially as it relates to their field
- Similar hardware experience as the hobbyist/student, but perhaps less "fresh" and more reliant on colleagues in this regard
- Extensive knowledge and experience in either or both
  - Spike-processing theory (neuron and synapse designs, refractory behavior, learning mechanisms, plasticity models, encoding and decoding techniques, training methods, etc.)
  - Applicative domain (signal and image processing, controls, robotics, autonomy, sensing, communication, etc.)
- Access to department resources, and thus potentially powerful PCIe-based FPGA accelerator cards (Alveo U50, DE10-Pro, etc.)

The typical primary goal of these users: **perform applied research to advance the state of the art, often requiring significant computing resources**.

### Engineer/Developer

These are the users with the greatest practical technical expertise and are usually responsible for the implementation of advancements that have been created by the researcher/SME.

- Extensive knowledge and experience in either or both
  - Software development (architecture, data structures, common algorithms, workflow, communication, concurrency, etc.)
  - Hardware design (materials, power, signal integrity, PCB, VLSI, RTL, communication, etc.)
- Similar understanding of neuromorphic computing as the hobbyist/student, perhaps more in the specific neuromorphic models they implement for researchers
- Varied understanding of domains to which spike processing is being applied, particularly dependent on how far removed the field is from their engineering or development education and experience
- Access to department resources similar to the researcher/SME, and thus potentially flexible SoC development boards for computing "at the edge" or "in the field" (this will be important).

The typical primary goal of these users: **solve a problem in the "real world" with the applied technology**.

## User Stories

With a good grasp of the various neuromorphic technology personas, we can proceed to tell some stories about their neuromorphic journeys.

### Hanna the Hobbyist and her Harmonica

#### Who is she?

Hanna is a musician. Her interest in technology has been excited by the various ways it has redefined music at every level and "stage" of production (see what I did there?). She has some experience with manipulating audio files and applying effects (filters). Hanna understands the basics of sound and vibration like frequency, amplitude, phase, resonance, and maybe even modulation. She learned about neuromorphic processing from a news article and decided to watch a short youtube video about it.

#### What is she trying to do?

Hanna decided a cool application for a spiking network might be to give her an AI accompaniment while she plays harmonica. She wants to train one to play alongside her—harmonizing when she takes the lead, and improvising a melody when she backs off. Hanna puts some recordings of her playing into Python and converts it into events of time and note number (with a value for rests of course). A little grading program based on the rules of [counterpoint](https://www.amazon.com/Counterpoint-4th-Kent-Kennan/dp/013080746X), and she has some networks singing.

Hanna begins to wonder if this is something that can actually be done in real time, at low power. If so, it might be something she could put in an effects pedal and even sell! Something like a Raspberry Pi would use too much power and needs to be kept cool, and a Pico wouldn't ever be able to keep up performing FFTs and running the network in realtime (the author is not convinced this is actually true, but assume *arguendo* it is). And so, our hero discovers the open-source Neuromorphic FPGA library.

#### What does she have?

Hanna doesn't yet have all the other pieces it would take to integrate this network into a standalone product, but there's no point in her gathering them unless and until she tests the network on some real hardware. She selects a tiny [iCEBreaker board](https://www.crowdsupply.com/1bitsquared/icebreaker-fpga) as her networks are quite small.

From what she did with training, Hanna has her PyFramework app agent ready to turn her recordings into `apply_spike()` and `run()` calls, and those `output_vectors()` results into synthesized notes.

#### What should her workflow look like?

Hanna should simply need to connect the board to her workstation via USB, install the EDA tool and our library, and swap to an `fpga.Processor`. Everything else about how she does her experimentation should be as close to the same as possible. The workflow should provide some power and resource utilization estimates for her, so she can get an idea of how much room she has for FFT and signal generation cores on that particular hardware, but it's likely not crucial for most hobbyists.

#### Are we there yet? What's missing?

We are *mostly* there in terms of pipeline (but not that particular hardware support). Currently Hanna would be able to perform the proof of concept, but would have to manually open the EDA tool to examine power estimates and resource utilization.

### Renato the Researcher and his RISP-brained Rulers

(The following may be a stretch as this author is not a proper researcher.)

#### Who is he?

Renato is a researcher interested in the capability of spiking networks to behave strategically. He uses or designs a simplified version of a grand strategy game in order to test how the networks fare against the traditional rules-based game AI, as well as one another given different network parameters.

Renato sets up spike encoders to translate information from the game/simulation environment, decoders to translate the network output spikes into ruler decisions, and a fitness function based on the rank of the network's nation relative to the rank at the start of the exercise. With just a single, albeit large, RISP network running against the rules-based AI agents in the sim, his workstation or development server can comfortably keep pace.

#### What is he trying to do?

However, now Renato wants to evaluate dozens, perhaps hundreds of agents simultaneously, and for longer time periods. Why? He notices a pattern that networks trained in one phase of the simulation often perform significantly worse in other phases, and the brief time slices do not adequately reward or punish the network for actions with long-term effects (forming alliances and/or rivalries, debt investing, overextension, etc.). Renato is also concerned that the networks are simply exploiting weaknesses in the rules-based AI and thus wants to field more neuromorphic and perhaps some deep-learning networks.

There's only one issue: that is a whole lot of compute, possibly so much that he would have to consider multiple nodes, and he's not that technical, and the department needs them for something else... Thankfully, the powers that be tell him they can spare a bit more material funding for his research, but they want him to meet that paper deadline. Desperate for acceleration solutions on a good chunk of budget, but not a whole lot of time, our hero discovers the open-source Neuromorphic FPGA library.

#### What does he have?

Armed with the department credit card, and after carefully estimating the resource utilizations for his networks, Renato selects a [DE10-Pro](http://de10-pro.terasic.com) for its comfortably massive 2.8M Logic Element count. His backup plan, if funds were tight, was to use some [cloud-based FPGA acceleration](https://aws.amazon.com/ec2/instance-types/f1/)

Like Hanna, Renato has everything ready to feed spikes in and get spikes out. He just needs a way to run ludicrous amounts of data through these networks.

#### What should his workflow look like?

What Renato does not have is *time*. Like Hanna's workflow, his should largely be "plug and play" aside from switching to the `fpga` namespace.

#### Are we there yet? What's missing?

In a word, **no**. We need a way of moving data through our existing AXI-Stream processor via PCIe. @BGull00 is currently working on the first cut of a Direct Memory Access interface, but it is primarily for on-SoC AXI bus data movement. Additionally, what we need to do for a cross-platform solution to this problem remains to be discussed. The cloud-based compute option is not even in its infancy; it has barely been conceived.

### Eun-ji the Engineer and her Eagle Sanctuary Monitor

#### Who is she?

Eun-ji is an experienced engineer in the field of wildlife conservation. She has a solid background in both hardware and software development, with a particular focus on low-power, edge computing solutions. Eun-ji understands the challenges of deploying systems in remote environments, where power is scarce and connectivity is limited. She is not particularly well-versed in neuromorphic computing but sees its potential for intelligent, low-power monitoring systems.

#### What is she trying to do?

Eun-ji has been tasked with developing a prototype monitoring system for an eagle sanctuary located in a remote, mountainous region. The system needs to track the movements and behaviors of the eagles using audio cues, and also detect human presence, potentially assisting in prevention of poaching and tracking of sanctuary workers for safety. Given the sanctuary's isolation and the importance of real-time data, the system must operate independently at the edge, processing large amounts of audio data to track the behavior of the eagles and apprise rangers to any human activity.

To meet these requirements, Eun-ji decides to leverage a Spiking Neural Network (SNN) implemented on an SoC-based edge device. The SNN will process audio data from microphone arrays directly attached to each monitoring station, identifying eagle calls, footsteps, voices, etc., and collaborating with other station networks to associate data and improve localization.

#### What does she have?

After estimating her potential resource usage and required connectivity, Eun-ji has selected an [Ultra96-V2](https://www.avnet.com/wps/portal/us/products/avnet-boards/avnet-board-families/ultra96-v2/) development board. She has set up the onboard software to utilize an attached low-bandwidth radio to communicate data back and forth with other nodes and the ranger base.

#### What should her workflow look like?

Eun-ji's workflow may involve more effort from her to integrate the spike processor into her particular solution, due to the multiple layers in her particular technology stack, and the *divergence of build and run environments*. In this case, as she's not (yet) integrating the spike processor into a deeper RTL design, she would likely want to leverage the existing API to apply spikes and run the neuroprocessor.

Eun-ji's workflow could thus be broken down into the following arcs.

1. In the *build environment*, train and test networks in software simulation, then "load" network onto a processor. **This arc would work in the exact same way as the workflows for Hanna and Renato.**
2. "Pack" that processor in an intermediate format that includes the FPGA image and metadata (hopefully just the original network JSON suffices for the latter).
3. If the changes in the spike processor create device tree changes, it will almost certainly require reconfiguration of the onboard system. This should probably be avoided if at all possible.
4. "Unpack" the processor in the *runtime environment* (load the bitstream and communication schema).
5. Use the unpacked processor with the standard `apply_spike()`, `run()`, and `clear_activity()` API calls. **This arc would work in the exact same way as the workflows for Hanna and Renato.**

This would allow maximum re-use of API code and minimize the number of necessary steps in a portable way. Technically, steps 2 and 4 could be automated, but it would rely on Eun-ji having her system set up in a certain way, and it offers little time savings benefit to justify that cost.

#### Are we there yet? What's missing?

**Not really.** As mentioned above, a first draft of AXI DMA is in progress. However, it is still to be determined how we can accomplish this in a way that is at least cross-platform. It may or may not be possible to do so in a way that is platforms-agnostic, the difference being whether supporting additional platforms or vendors requires additional features. We do not yet have a way to pack and unpack processors, but this writing exercise has elucidated the need for that functionality.

## Hardware Interfaces

### UART

This is alive and well, fully functional for the hobbyist or student. It will probably be the best for testing of more complicated networks as well until we have PCIe DMA communication (and PCIe-based hardware) in hand.

### AXI DMA

@BGull00 is hard at work on this, and the sims thus far look promising. I think the challenge to integrating with this repo may be that we need to prioritize a build strategy which avoids device tree changes and lets the communication schema be easily communicated or deduced from the network JSON.

### PCIe DMA

This interface is still being planned, and will be crucial for any attempt at FPGA-accelerated cloud containers.

## Software Workflow(s) Steps

### Building

This workflow is functional for our canary board, the Basys3. We should add more EDA tools to this flow and work out the particulars that will allow this to be a truly universal tool.

### Pack/Unpack

This has not yet been implemented, but has just recently been identified as a crucial feature for SoC-based user stories.

### Running

This part of the workflow should be completely platform-agnostic. It is currently possible to interface with processors at runtime in other languages or with other hardware cores.