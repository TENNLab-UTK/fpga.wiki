The maximum speed figures for the RISP processors can be a little bit complex because of the different RISP-n sizes and combinations of source and sink modules the user has to maximize throughput. I’m going to start at the network level and explain how it bottlenecks from there.

# Definitions and Qualitative Explanation

The “network” module can operate at one run per clock. From this point, let's refer to all operation times in terms of clock cycles: $$O(1)$$.

The “source” modules may restrict how often the network gets input. For example, the Dispatch Source uses a clock cycle to receive each spike command, whereas the Stream Source can clear, spike, and run in a single clock, but it’s message format is longer and this will demand more interface bandwidth for low-density spiking.
The “sink” modules restrict speed on the output in the same way. Networks with larger numbers of output neurons with sparse activity can use the shorter message sizes of the Dispatch Sink, but otherwise the Stream Sink can send the full output raster in a single clock.

# Throughput Figures

## Before Communication Bottlenecks

SISO processor: can still run at whatever clock rate the hardware can support, irrespective of size or activity level, $$O(1)$$.

Let $$n_\textrm{inp}$$ be the expected number of input spikes per run and $$n_\textrm{out}$$ be the same for output neuron fires. These can and indeed may often be $$<1$$.

DIDO processor: will have performance proportional to the activity level, $$O(n_\textrm{inp} + n_\textrm{out} + 1)$$.

DISO and SIDO: $$O(n_\textrm{inp} + 1)$$ and $$O(n_\textrm{out} + 1)$$ scaling respectively. 

_This actually brings to light a pretty important flaw in the Dispatch Source: it doesn’t queue up the next spikes while the network is running. This is a limitation of the AXI Stream protocol; the processor can’t inform the AXIS master that it is ready for only SPK instructions and must wait on RUN calls; it’s either ready for transmission or it isn’t. Without a more nuanced backpressure system, we would have to make an educated guess for how many runs to buffer, and then we would have to deal with reporting a buffer overflow, and suddenly everything is very complicated._

## Communication Limitations

The interface limitations create a multiplier: the number of clock cycles to send or receive a packet of a given type, represented by $$p$$ with subscripts. Note unlike activity level, packet sizes correspond to processor type. Use the `packet-vis` tool and baud rates to approximate this. For 8N1 UART, see below:

$$
p = f_\textrm{clk}\frac{\textrm{packet\\_size\\_bytes}}{10 \cdot \textrm{baud\\_rate}}
$$

SISO: fairly simple, bound by the worst case packet, $$O(max(p_\textrm{inp}, p_\textrm{out}))$$

SIDO: $$O(p_\textrm{out} * n_\textrm{out} + \textrm{max}(p_\textrm{out}, p_\textrm{inp}))$$

DIDO: complex as it depends on both the worst case packet but also the activity-weighted sum of packet sizes (would be $$\textrm{max}$$, but the aforementioned flaw applies), $$O(p_\textrm{inp} * n_\textrm{inp} + p_\textrm{out} * n_\textrm{out} + \textrm{max}(p_\textrm{inp} * \textrm{min}(n_\textrm{inp}, 1), p_\textrm{out}))$$

DISO: $$O(p_\textrm{inp} * n_\textrm{inp} + \textrm{max}(p_\textrm{inp} * \textrm{min}(n_\textrm{inp}, 1), p_\textrm{out}))$$

_Note the term_ $$p_\textrm{inp} * \textrm{min}(n_\textrm{inp}, 1)$$ _as opposed to simply_ $$p_\textrm{inp}$$ _is due to the Dispatch Source's ability to create multiple runs from a single packet when the input spike activity_ $$n_\textrm{inp} < 1$$.