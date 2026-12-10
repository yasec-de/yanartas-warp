# Yanartas "warp" Pillowbox Payload

This repository contains *warp*, an evaluation payload for a [Yanartas
Pillowbox](https://ashen.yasec.de/yanartas-pillowbox) mesh that integrates a [Raspberry Pi Compute Module
5](https://pip-assets.raspberrypi.com/categories/944-raspberry-pi-compute-module-5/documents/RP-008180-DS-7-cm5-datasheet.pdf)
with an advanced mesh monitoring circuit based on [Time-Domain
Reflectometry](https://en.wikipedia.org/wiki/Time-domain_reflectometer). The assembly consists of two boards, named
`power` and `sensing`. The `power` board, which can be found in the `power` directory, contains the DC/DC power supply,
power line filtering, and carries the payload Raspberry Pi CM5. The `sensing` board contains the full TDR-based mesh
monitoring frontend including a chonky microcontroller that runs `ashen-firmware`.

*warp* is meant to evaluate the TDR-based mesh sensor circuitry. In a separate project, *weft*, additional analog
environmental sensors such as light and temperature sensors will be evaluated. The final Yanartas hardware will
integrate both.

> [!IMPORTANT]
> This hardware is work in progress. As of December 2026, boards have been manufactured and tested, and a revision of
> the design fixing found issues is underway. The found issues are listed at the bottom of this document.

## Theory of Operation

In this section, we'll cover the background of the TDR technique we evaluate in this prototype. The tech is based on a
[paper](https://eprint.iacr.org/2025/1962) written by jaseg. For a deeper dive into the tech, have a look at the paper.

### Tamper-Sensing Meshes

Tamper-sensing meshes are circuit structures that are used to detect physical intrusion attempts into secure hardware
devices. They consist of a *substrate*, usually some kind of printed circuit board material, that is
covered with one or more electrically conductive *traces* that are folded back and forth on themselves in serpentine
patterns that are designed to cover the entire surface without gaps. Each trace forms a complete loop, and a *monitoring
circuit* checks whether these traces are intact. Usually, monitoring circuits check that each traces is unbroken end to
end, and in meshes with multiple traces check that there are no short circuits from one trace to the next. Sometimes,
monitoring circuits additionally verify that the electrical resistance of each trace remains the same, which is meant to
detect when an attacker tries to bridge over a longer part of the trace using a short piece of wire.

Below are some photos of real tamper-sensing meshes. First, here is a photo of a mesh on a standard rigid fiberglass
PCB.

![Meandering trace covering an area on a PCB with golden contact pads in the middle, surrounded by a grounded golden
contact ring](images/pcb_mesh.jpg)

Since it's difficult to cover all sides of a device with PCBs, meshes are often made from flexible circuit boards. One
example is in the photo below. The brown color is characteristic of the polyimide plastic that's usually used for these
flexible printed circuits.

![A FPC with a squiggly mesh pattern on it folded to conform to the inside of a cast zinc "lid" that could sit on top of
a PCB.](images/fpc_mesh.jpg)

Sometimes, for high-security applications, meshes are made in custom manufacturing processes from special materials,
with the goal that they are harder to manipulate without breaking them. Below is an example of a mesh technology that is
widely used in industrial, high-security hardware security modules. The traces are printed with a carbon ink on a
plastic substrate, and the mesh is adhered to a metal enclosure with a black glue that is designed to both look like the
black traces, and to tear apart the traces when you try to lift off the mesh.

![A mesh made from a crosshatch pattern of several layers of black material traces on a transparent substrate, glued to
a metal enclosure. Part is peeled up using tweezers. Structure size looks rather coarse](images/gore_mesh.jpg)

### Differential Signals in Printed Circuit Boards

### Time-Domain Reflectometry

Time-Domain Reflectometry (TDR) is like some sort of echolocation or radar for locating faults inside a cable, or other
channel. It works by sending a fast pulse into one end of the cable, and then listening for reflections of that pulse
coming back out the same end. Along the channel, any steps in impedance such as partal breaks or shorts will reflect
part of the incident pulse. Since the pulse takes some time to traverse the channel, and the reflections take some time
to traverse back to the input, at the input the reflections end up forming a profile of the channel's impedance across
time and distance.

The main challenge with TDR is that any imperfections in the stimulus pulse will smear out the response a reflection
creates at the input. This means that to precisely image the true impedance profile of the channel, you need a very
clean, precise edge with a fast rise time.

### Equivalent-Time Sampling

While you could directly digitize the signal coming out of the channel in a TDR setup, doing so would be quite
cumbersome since in time, this signal is shaped by the speed of light in the channel, so channels in the centimeter to
meter range usually produce responses that are only a few nanoseconds in length. A more practical approach is to use
equivalent-time sampling, where for each stimulus pulse sent into the channel instead of recording the entire response
in real time, you record only a single instant of the response, and sweep when you pick that instant from one stimulus
pulse to the next. By later on re-assembling these instantaneous samples into a waveform, you get a view of the fast,
high-frequency channel TDR response while taking individual samples at a much slower rate.

TDR is particularly well-suited to equivalent time sampling for two reasons. One is that in TDR, you naturally have
precise control over the timing of both stimulus and sampling, so it's easy to pick when to sample the response. The
other reason is that in TDR for the stimulus you need a fast edge generator anyway, and a fast edge generator is a key
component of a fast sampling stage.

### Putting it All Together

For this TDR prototype, we use a Gowin `GW1NZ` FPGA. This is a relatively cheap (~6 USD in single quantities on LCSC at
the time of writing) small FPGA (starting at ~1k LUTs) that in contrast with other low-end FPGAs has an analog output
delay primitive on its IOs that allows you to adjust the position of output edges in a few dozen picosecond increments.
Note that while the FPGA can adjust edge position precisely, that adjustment is static, i.e. it affects all edges,
leading and trailing until re-adjusted. Also, the *width* of pulses the FPGA can generate is still limited to somewhere
in the order of a nanosecond.

The PCB feeds the outputs of this FPGA into a HDMI/DisplayPort redriver IC that is used to speed up the pulses' edges.
For evaluation, I prepared two copies of the board, one with this redriver as in the design files, and one with this
redriver removed and replaced by a few jumper links to evaluate the speed-up provded by the redriver.

Following the redriver is a passive splitter and a pair of sampling gates built using pairs of
[`BAT15-04W`](https://www.infineon.com/assets/row/public/documents/24/49/infineon-bat15-04w-ds-en.pdf) dual RF schottky
diodes. In the layout, care has been taken to keep all differential signals including the sampling gate strobe signal
routed with equal lengths on both ends to minimize skew.

The long pulses that come out of the FPGA are suitable as TDR stimulus pulses right away. Meanwhile, the schottky diode
sampling gate requires a short impulse as its strobe, not a long pulse. To make short impulses out of the long pulses
that the FPGA generates, we use a clip line. A clip line is just a transmission line stub with a known length that is
terminated in a short. When the leading edge of the long pulse arrives at the clip line, it starts traversing it to the
end. At the end, it gets reflected by the short in opposite polarity, and the inverted reflection traverses the
transmission line back to the start. After arriving back at the start, the inverted reflection combines with the
original long pulse at an offset of one transmission line round trip time, cancelling it out. The result is that the
clip line shortens the long pulse to a short pulse whose length is twice the propagation delay inside the clip line's
transmission line.

While in theory a clip line is terminated by a short, in practice things are slightly more complicated. First, you can't
just short the two lines of a diffpair in a circuit like ours since they may be sitting at different DC bias voltage
levels. To mitigate that, we short the transmission line using two capacitors: A tiny 0402 one that covers higher
frequencies in front of a larger 0603 one that covers lower frequencies. We also use the clip line's far-end termination
to feed the sampling gates' diode bridges' bias voltages that come from two DAC outputs of the on-boardj STM32
microcontroller through a pair of high-value resistors. Finally, to make sure there is a path to ground from both ends
of the diff pair in case the input signal has some skew (i.e. a common-mode component in addition to its
differential-mode components) to it, we need two more caps, one from each side of the diff pair to ground.

#### Signal level control

We control the overall amplitude of the stimulus and strobe signals in two stages. First, we have all of them connect to
a single IO bank of the FPGA, which is connected to a lower-voltage VDD. We found 1.8V is a good setting. Second, we
attenuate the FPGA's output using resistors. In the redriver-fitted board, we simply use serires resistors that combine
to essentially form a voltage divider with the redriver's 100 ohm differential input impedance. In the redriverless
board, we insteda fitted an additional shunt resistor across the differential pair where it enters the splitter's DC
decoupling capacitors. Levels can be adjusted by choosing these resistor values.

#### Signal switching options

In the design, we support two 30-pin mesh connectors conforming to the [Yanartas mesh connector
spec](https://ashen.yasec.de/docs/yanartas-connector-specs/). Each connector carries up to six differential mesh loops
for twelve total across the two connectors. Each differential loop consists of two looped traces laid out in parallel at
a constant distance to form a differential pair. The connector carries both ends of each loop. One end will be connected
to the sampler, and the other end to a selectable *termination*, i.e. a resistor, open circuit or short circuit. The
termination sits at the far end of the mesh and absorbs or reflects the TDR stimulus pulse when it arrives there. The
side of the mesh where the TDR stimulus flows into the mesh is called *send*, and the side where it comes out to arrive
at the termination is called *return*.

The design has two differential samplers that can operate simultaneously. These two samplers are connected to the twelve
ports across the two connectors in turn by switching the TDR signal using high-speed differential switches. The
high-speed switches used here are all switches that are originally meant for high-speed display protocols such as HDMI
or DisplayPort. Since these signals are also just high-speed differential signals, these switches are essentially just
differential RF switches, and for most of them there is no reason why you couldn't use them for other arbitrary signals
like our TDR signals. In cases where the switch does contain some protocol logic for things like hot-plug detection,
link training, or auxiliary data channels, that logic can often be disabled or overridden using pin straps or by
configuring the chip through an I2C interface.

We use three types of these differential switches in this design: First, `TMUXHS4212` is a two-to-four port multiplexer
that connects the two samplers to either of two pairs of output ports. Each sampler is connected to one input port, and
the two pairs of output ports go to separate output networks for each of the two mesh connectors.

The next chip in the chain is `TMUXHS4446`. This chip is originally meant for certain USB type C applications where
separate DisplayPort and USB signals need to be multiplexed to the same connector. It has four inputs, and six outputs.
We use this chip not for switching between ports, but instead to switch around the direction of the mesh (i.e. which end
of the loop the signal is injected from) and simultaneously to select the termination at the other end. We have two
termination options: A *matched load*, which is a resistor that absorbs the entire incident pulse, as well as a *short
circuit*, which is a capacitor that reflects the entire incident pulse at opposite polarity. This type of USB C
multiplexer chip just happens to be able to do both the direction swapping and the termination selection in a single
chip. The input of this switching stage are two send lanes, and the output are two send and two return lanes.

The final chip in the chain is `PI3WVR41310`. This chip is a 4-to-12 multiplexer for USB C and DisplayPort applications.
It's meant to connect one port with four lanes to one of three ports with four lanes each. We use it to connect the
output of the previous stage, which is two send and two return lanes, to the connectors, which have six send and six
return lanes each.

### Characterization Results

jaseg did bringup and characterization on the warp design. As part of that, they tuned the load impedance of the driver
outputs to achieve maximum signal. Below are direct measurements of the stimulus and strobe signals. All measurements
were taken on a Siglent `SDS7304A` 4 GHz oscilloscope. Single-ended measurements were taken using a Siglent `SAP2500`
active probe, and differential measurements were taken using a Siglent `SAP5000D` active differential probe. Note that
despite the high bandwidth of these probes, at the speed of these edges they still degrade rise time to an extent.

> [!NOTE]
> These measurements were of course taken by hand, but an LLM (Claude Fable 5.2) was used to run the probing session
> mostly hands-free (holding a differential probe steady is hard enough). The LLM was given a list of probing points,
> board CAD files, and network access to the oscilloscope, and instructed to run the data acquisition. All measurements
> were checked by eye, so major errors are unlikely. The LLM-generated one-off helper scripts are archived in a separate
> repo [here](https://git.yasec.de/yasec/yanartas-warp-bringup).

#### Sampled Signal at the ADC

The following plot shows the sampled signal at the ADC. In the case where the sampler is driven directly from an FPGA IO
instead of through the redriver, we get a much cleaner signal. This is because the higher amplitude of the strobe lets
the sampling gates work at much better efficiency, passing more of the input signal though, which results in a much
larger amplitude at the ADC. Note the different vertical scale of the top and bottom plots.

![Two plots, top labelled "direct FPGA IO" showing a smooth signal sampled to a stairstep-looking curve, bottom one
labelled "with redriver" showing a similar curve but very noisy with no discernible
stairsteps.](images/adc_sampled_shape.png)

#### Shape of the Gate Pulse

The following plot shows the shape of the strobe signal right at the sampling diodes. As we can see, the clip line does
its job and we get a nice peak. However, we see some imperfections. First, the peak is much wider than it should be,
indicating that the parasitics around the clip line add delay to the clip line. Second, we see risetime is only 250 ps
in the best case, which means that the FPGA's IO slew rate limits us here. In the case with redriver, we see that we get
really poor amplitude, which leads to the sampling gate barely turning on, and also results in poorer rise time due to
parasitics. Finally, we see some ripple beyond the strobe itself, which indicates the signal is bouncing back and forth
inside the clip line and nearby structures due to imperfect termination and impedance matching between structures.

![Side-by-side plots of short positive and negative pulses, plots labelled "direct FPGA IO" and "with redriver". The
direct case has 250 picosecond rise and fall time, and the redriver case has 400 to 450 picosecond rise and fall
time.](images/gate_pulse_shape.png)

#### Shape of the Stimulus Pulse at the Mesh

Finally, the following plot shows the shape of the stimulus pulse at the mesh interface. It looks as expected given the
measurements above, but with one additional imperfection: Risetime is fairly bad, which indicates that the switching
stages cost us some bandwidth. A possible mitigation for that could be to place the couplers and an amplification stage
behind the switches, but that would add a lot of chips and bom cost.

![Two plots like in the previous picture, but showing edges, not pulses. Rise and fall times are 1000 to 1400
picoseconds in both cases now.](images/mesh_stimulus_shape.png)

### Future Work

The following points are TBD for the next stage of prototyping.

* During our experiments, we found that the redriver IC adds no measurable speedup to the circuit. While it might add
  some speed to the stimulus edges, its limited output amplitude only weakly drives the sampling gates' RF schottky
  diodes. The resulting circuit works, but has little headroom. By driving the diodes directly from the FPGA's outputs
  combined with some static reverse bias, we actually achieve the same resulting sampling speed despite the FPGA's
  outputs being slower since the FPGA is able to drive the diodes harder. As a result, in the next design iteration we
  will remove the redriver entirely. This will also save a bit of BoM cost.

* During our research, we found that WCH IC, a Chinese chip maker that is most well-known for its incredibly cheap and
  solid USB-to-serial chips, happens to have [a large
  portfolio](https://www.wch-ic.com/products/productsCenter/otherChip?categoryId=69&tName=Analog%20switches) of
  high-speed signal switches just like the ones we use here. In fact, it seems that many of their chips are clones or
  close analogs of some of the TI or Diodes parts that we use here. In the next iteration of the circuit, we will
  evaluate some of these switch ICs. Not only are they lower cost, it's also always a good idea to have multiple options
  for critical parts like these.

* Some of the resistor values need to be adjusted to match TDR send and sampling levels. While the sampling bridge
  benefits from large strobe levels since they allow for some reverse bias to be applied, the stimulus must be kept
  small enough that the part of it that goes into the sampling gates through the splitter doesn't forward-bias the
  sampling diodes. A safe level is in the order of 200 mV differential.

* At critical points, the signal should be intercepted using Murata SWG connectors (MM8030-2610) to allow for easy 50R
  impedance probing.

## License

© 2026 Dr.-Ing. Jan Sebastian 'jaseg' Götte

This project is licensed [CERN-OHL-S v2](https://ohwr.org/cern_ohl_s_v2.txt).

## LLM/AI Policy

LLMs use is only accepted in this project for research, formatting or review tasks. See
[`llm-policy.md`](./llm-policy.md) for details.
