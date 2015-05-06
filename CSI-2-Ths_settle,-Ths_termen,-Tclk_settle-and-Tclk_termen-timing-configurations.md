# Background

## What is UI (Unit interval)

As per MIPI DPHY spec, 


![Meaning of UI](https://github.com/hvaibhav/Personal-Wikies/blob/master/images/csi2-ui.png)




## Data Lane and Clock Lane timing waveforms

Below is the table which explains the sequence flow of CSI protocol and its timing requirements



Start of Transmission waveform

![Data Lane timing Waveform](https://github.com/hvaibhav/Personal-Wikies/blob/master/images/csi2-sot.png)




![Clock Lane timing Waveform](https://github.com/hvaibhav/Personal-Wikies/blob/master/images/csi2-clk-lane-waveform.png)


![Clock Lane transmission](https://github.com/hvaibhav/Personal-Wikies/blob/master/images/csi2-clk-transmission.png)

# References

Please refer to the MIPI DPHY spec. For this document I have referred to mipi_D-PHY_specification_v1-1.pdf
Especially the page no 32 [6.4.2 Start of Transmission]
           the page no 84 [Page 84. Figure 52 DDR clock definition]
           the page no 32 [Page 50,51. Table 14 Global Operation Timing Parameter]
           the page no 32 [Page 40. Figure 21 Clock Lane]


Please refer to OMAP3ISP TRM, as it has some good explanation about these parameters.