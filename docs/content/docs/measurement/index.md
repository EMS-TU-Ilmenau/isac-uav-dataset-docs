---
title: Measurement
weight: 20
description: >-
  The measurement campaign, hardware setup, signal parameters, and
  groundtruth acquisition for the ISAC UAV Dataset.
---

This page introduces the measurement campaign that produced the data in this dataset.
We focus on the details relevant to the dataset and refer to [1] for a more detailed description of the measurement setup.

## Measurement Impressions
Flight area for the measurement in Ilmenau, Germany.
{{< figure src="flight_area.jpg" alt="Flight area in Ilmenau, Germany" caption="Flight area for the measurement campaign in Ilmenau, Germany." >}}

## Hardware and Signal Parameters

The following signal parameters were used in the Software-Defined-Radios (SDRs); subcarrier counts are given as used/total.
During the measurement, a single transmitter would send a continuous, OFDM-like signal, that is captured by the three receivers VGH0, VGH1, and VGH2.
All antennas were placed on the roof of the Fraunhofer IIS building in Ilmenau, with the UAV flying in its vicinity.

> [!NOTE]
> Data from the **RadioLab** Rx is currently not part of the dataset.

The **FS740 GPSDO** (GPS-disciplined oscillator) marked in the figure provides the reference clock shared by the transmitter and receivers; see [Postprocessing]({{< relref "postprocessing" >}}) for how it is used to correct synchronization errors.

<div class="measurement-hw-layout">

<div class="measurement-hw-layout__figure">

{{< figure src="fhg-antenna.png" alt="Antenna placement on the Fraunhofer IIS building" caption="Receiver antenna placement on the Fraunhofer IIS building. Rx1, Rx2, and Rx3 correspond to VGH0, VGH1, and VGH2 respectively." >}}

</div>

<div class="measurement-hw-layout__table">

| Parameter     | Value        |
| ------------- | ------------ |
| Center Freq.  | 3.75 GHz     |
| Sampling Rate | 100 MSPS     |
| Bandwidth     | 80 MHz       |
| Symbol Len.   | 16 $$\mu s$$ |
| Subcarriers   | 1280/1600    |

</div>

</div>

## Reference Frame

All positions in this dataset — the Rx antennas and the UAV target — are measured with RTK GNSS receivers and reported as East/North/Down offsets from a fixed SAPOS base station.
Down is positive toward the Earth's center, so a negative value means the point lies above the base station.
The SAPOS base station is located at:

<div class="measurement-full-table">

| Latitude [deg] | Longitude [deg] | Height [m] |
| --------------- | ---------------- | ---------- |
| 50.6810242      | 10.9349631       | 550.20     |

</div>

## Antenna Positions

Below are the antenna positions for the measurement campaign, relative to the SAPOS base station described above.
The position of each Rx antenna was measured with the RTK receiver over a period of at least 1 minute, recording ~ 600 positions.
To obtain the positions below, the first and last 100 values were discarded and the remaining values were averaged.

<div class="measurement-full-table">

|                     | VGH0      | VGH1      | VGH2      |
| ------------------- | --------- | --------- | --------- |
| Latitude [deg]      | 50.6933455 | 50.6934106 | 50.6936067 |
| Longitude [deg]     | 10.9369967 | 10.9368348 | 10.9363507 |
| Height [m]          | 565.18    | 565.18    | 565.35    |
| rel. Pos. East [m]  | -119.18   | -130.62   | -164.82   |
| rel. Pos. North [m] | 1238.43   | 1245.66   | 1267.49   |
| rel. Pos. Down [m]  | -52.76    | -52.76    | -52.92    |

</div>

## Groundtruth

To evaluate the localization results, the groundtruth position, velocity, and acceleration of the UAV are recorded with a u-blox ZED-F9P RTK dual-band GNSS receiver, in the same reference frame described above.

---

**References**

[1] - Measurement Testbed for Radar and Emitter Localization of UAV at 3.75 GHz, Julia Beuster, Carsten Andrich, Michael Döbereiner, Steffen Schieler, Maximilian Engelhardt, Christian Schneider, and Reiner Thomä, 17th European Conference on Antennas and Propagation (EuCAP), 2023, DOI: 10.23919/EuCAP57121.2023.10133118
