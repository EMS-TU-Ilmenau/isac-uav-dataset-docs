---
title: Data Format
weight: 40
description: >-
  The H5 file structure, scenario naming convention, and the full list of
  available UAV flight scenarios.
---

The measurement files are stored in H5 file format.

H5 is hierarchical and self-describing: related arrays and their metadata — channel data, delay/Doppler estimates, antenna positions, timestamps — live together in one organized file instead of needing separate sidecar files.

It also supports reading just a slice of a dataset instead of the whole file, which matters given the size of this dataset (200 GB for the reduced version, 4 TB in full) — you can load a single antenna's data or a snapshot range without pulling the entire file into memory.

Finally, H5 has mature library support across Python, MATLAB, and C/C++, so working with it doesn't require any custom serialization code.

Each scenario is recorded as two file types — channel and target — once per receiver, for 6 files in total (see [Getting Started]({{< relref "getting-started" >}}) for the full breakdown).
The channel file includes the channel frequency response and the estimated delay and Doppler of the target, together with the positions of the receiver and transmitter antennas.
The target file includes the localization information (position, velocity, and acceleration) from an on-board RTK receiver.
The timestamps of the data are available in both files as metadata.

To distinguish between scenarios and make it easy to select a specific UAV route, the measurement files are cropped into smaller files that follow this naming convention:

`<Start Point>to<End Point>_H<Height [m]>_V<Target velocity [m/s]>_<Rx>_<channel|target>.h5`

`<Rx>` is one of `VGH0`, `VGH1`, or `VGH2` — see [Measurement]({{< relref "measurement" >}}) for their positions.
The scenario names listed further below (e.g. `0to1_H15_V5`) are this pattern without the `_<Rx>_<channel|target>` part — each one expands to the 6 actual files described above.

The values for `Start Point` and `End Point` are illustrated on the interactive trajectory map below.
Click the markers to see a label and description.
<iframe width="100%" height="500" frameborder="0" allowfullscreen allow="geolocation" src="//umap.openstreetmap.fr/en/map/untitled-map_966648?scaleControl=false&miniMap=false&scrollWheelZoom=false&zoomControl=true&editMode=disabled&moreControl=true&searchControl=null&tilelayersControl=null&embedControl=null&datalayersControl=true&onLoadPanel=undefined&captionBar=false&captionMenus=true"></iframe><p><a href="//umap.openstreetmap.fr/en/map/untitled-map_966648?scaleControl=false&miniMap=false&scrollWheelZoom=true&zoomControl=true&editMode=disabled&moreControl=true&searchControl=null&tilelayersControl=null&embedControl=null&datalayersControl=true&onLoadPanel=undefined&captionBar=false&captionMenus=true">See full screen</a></p>

> [!NOTE]
> The velocity stated in the scenario name is not the actual velocity of the UAV, but rather its maximum allowed velocity.
> Use the groundtruth files to check the RTK measured velocity at all available snapshots.

## Data Structure

The structure of the `*.h5` files is illustrated below.
For programmatic examples of how to read the files, please refer to [Examples]({{< relref "examples" >}}).

### Channel File Structure

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 12, "rankSpacing": 24}}}%%
graph TD
    A[Channel .h5] --> B[AntennaPositions]
    B --> B1[PositionRx] --> B1D[Data]
    B --> B2[PositionTx] --> B2D[Data]
    A --> C[TargetParameters]
    C --> C1[Doppler] --> C1D[Data]
    C --> C2[Delay] --> C2D[Data]
    A --> D[Channel]
    D --> D1[FrequencyResponses] --> D1D[Data]
```

```python
import h5py
import numpy as np

h5_channel = h5py.File("1to2_H15_V11_VGH0_channel.h5", "r")

# Channel frequency response, shape (n_snapshots, n_freq)
channel = np.array(h5_channel["Channel/FrequencyResponses/Data"]).view(np.complex64).squeeze()

# Estimated target delay and Doppler, one value per snapshot
delay = np.array(h5_channel["TargetParameters/Delay/Data"])
doppler = np.array(h5_channel["TargetParameters/Doppler/Data"])

# Rx and Tx antenna positions
rx_pos = np.array(h5_channel["AntennaPositions/PositionRx/Data"]).view(np.float64).squeeze()
tx_pos = np.array(h5_channel["AntennaPositions/PositionTx/Data"]).view(np.float64).squeeze()
```

### Target File Structure

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 12, "rankSpacing": 24}}}%%
graph TD
    T[Target .h5] --> T1[Accelerations] --> T1D[Data]
    T --> T2[Velocities] --> T2D[Data]
    T --> T3[Positions] --> T3D[Data]
```

```python
import h5py
import numpy as np

h5_target = h5py.File("1to2_H15_V11_VGH0_target.h5", "r")

# UAV position, velocity, and acceleration over time
uav_pos = np.array(h5_target["Positions/Data"]).view(np.float64).squeeze()
uav_vel = np.array(h5_target["Velocities/Data"]).view(np.float64).squeeze()
uav_acc = np.array(h5_target["Accelerations/Data"]).view(np.float64).squeeze()
```

## Available Scenarios

> [!NOTE]
> In general, each scenario was flown at a height of 15 m and 30 m **and** at a maximum velocity of 5 m/s and 11 m/s.

The two flight heights give different propagation conditions for the same route.
At 15 m, the UAV stays close to the urban clutter layer (building facades and other low obstacles), producing more severe multipath and occasional partial occlusion — useful for testing robustness against ground-level interference.
At 30 m, the UAV is further above that clutter layer, giving a cleaner line of sight to the roof-mounted Rx antennas and a different bistatic/multistatic geometry — a good baseline for isolating delay/Doppler estimation performance from multipath effects.

Below is the full list of available scenarios, grouped by flight height and target velocity.
Not every start/end point combination exists at every height and velocity — only the entries listed actually have measurement files.
You can also select these scenarios interactively by running `python downloader.py` in a terminal.
Each scenario name can be passed directly to `downloader.py --scenario`, e.g.:

```
python downloader.py --scenario 1to2_H15_V11 2to3_H15_V11
```

See [Getting Started]({{< relref "getting-started" >}}) for the full download setup.

<label for="scenario-filter" class="scenario-filter-label">Filter scenarios</label>
<input type="search" id="scenario-filter" class="scenario-filter-input" placeholder="e.g. '3to4' or 'V11'…">
<p id="scenario-filter-empty" hidden style="margin-bottom:1rem; color:var(--brand-text-muted, #6b7280);">No matching scenarios.</p>
<script>
document.getElementById('scenario-filter').addEventListener('input', function (e) {
  var q = e.target.value.trim().toLowerCase();
  var anyVisible = false;
  document.querySelectorAll('.scenario-table tbody tr').forEach(function (row) {
    var match = row.textContent.toLowerCase().includes(q);
    row.style.display = match ? '' : 'none';
    if (match) anyVisible = true;
  });
  document.getElementById('scenario-filter-empty').hidden = anyVisible;
});
</script>

<div class="scenario-tables-layout">

<div class="scenario-tables-layout__item">

### Flight height: 15 m

| v=5 m/s     | v=11 m/s     |
|-------------|--------------|
| 0to1_H15_V5 | 1to2_H15_V11 |
| 0to9_H15_V5 | 2to1_H15_V11 |
| 1to2_H15_V5 | 2to3_H15_V11 |
| 2to1_H15_V5 | 3to2_H15_V11 |
| 2to3_H15_V5 | 3to4_H15_V11 |
| 3to2_H15_V5 | 4to3_H15_V11 |
| 3to4_H15_V5 | 4to5_H15_V11 |
| 4to3_H15_V5 | 5to4_H15_V11 |
| 4to5_H15_V5 | 5to6_H15_V11 |
| 5to4_H15_V5 | 6to5_H15_V11 |
| 5to6_H15_V5 | 6to7_H15_V11 |
| 6to5_H15_V5 | 7to6_H15_V11 |
| 6to7_H15_V5 | 7to8_H15_V11 |
| 7to6_H15_V5 | 8to7_H15_V11 |
| 7to8_H15_V5 |              |
| 8to7_H15_V5 |              |
{.scenario-table}

</div>

<div class="scenario-tables-layout__item">

### Flight height: 30 m

| v=5 m/s     | v=11 m/s     |
|-------------|--------------|
| 1to2_H30_V5 | 1to0_H30_V11 |
| 2to1_H30_V5 | 1to2_H30_V11 |
| 2to3_H30_V5 | 2to1_H30_V11 |
| 3to2_H30_V5 | 2to3_H30_V11 |
| 3to4_H30_V5 | 3to2_H30_V11 |
| 4to3_H30_V5 | 3to4_H30_V11 |
| 4to5_H30_V5 | 4to3_H30_V11 |
| 5to4_H30_V5 | 4to5_H30_V11 |
| 5to6_H30_V5 | 5to4_H30_V11 |
| 6to5_H30_V5 | 5to6_H30_V11 |
| 6to7_H30_V5 | 6to5_H30_V11 |
| 7to6_H30_V5 | 6to7_H30_V11 |
| 7to8_H30_V5 | 7to6_H30_V11 |
| 8to7_H30_V5 | 7to8_H30_V11 |
|             | 8to7_H30_V11 |
{.scenario-table}

</div>

</div>
