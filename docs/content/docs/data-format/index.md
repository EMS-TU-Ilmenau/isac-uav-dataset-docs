---
title: Data Format
weight: 40
description: >-
  The H5 file structure, scenario naming convention, and the full list of
  available UAV flight scenarios.
---

The measurement files are stored in H5 file format.
For each scenario there are two files.
The channel file includes the channel frequency response and the estimated delay and Doppler of the target, together with the positions of the receiver antennas.
The target file includes the localization information (position, velocity, and acceleration) from an on-board RTK receiver.
The timestamps of the data are available in both files as metadata.

To distinguish between scenarios and make it easy to select a specific UAV route, the measurement files are cropped into smaller files that follow this naming convention:

`<Start Point>to<End Point>_H<Height [m]>_V<Target velocity [m/s]>_<Rx>_<channel|target>.h5`

The values for `Start Point` and `End Point` are illustrated on the interactive trajectory map below.
Click the markers to see a label and description.
<iframe width="100%" height="500px" frameborder="0" allowfullscreen allow="geolocation" src="//umap.openstreetmap.fr/en/map/untitled-map_966648?scaleControl=false&miniMap=false&scrollWheelZoom=false&zoomControl=true&editMode=disabled&moreControl=true&searchControl=null&tilelayersControl=null&embedControl=null&datalayersControl=true&onLoadPanel=undefined&captionBar=false&captionMenus=true"></iframe><p><a href="//umap.openstreetmap.fr/en/map/untitled-map_966648?scaleControl=false&miniMap=false&scrollWheelZoom=true&zoomControl=true&editMode=disabled&moreControl=true&searchControl=null&tilelayersControl=null&embedControl=null&datalayersControl=true&onLoadPanel=undefined&captionBar=false&captionMenus=true">See full screen</a></p>

> [!NOTE]
> The velocity stated in the scenario name is not the actual velocity of the UAV, but rather the maximum velocity of the target UAV.
> Use the groundtruth files to check the RTK measured velocity at all available snapshots.

## Data Structure

The structure of the `*.h5` files is illustrated in the following figures.
For programmatic examples how to read the files, please refer to [Examples]({{< relref "examples" >}}).

### Channel File Structure
{{< figure src="treeview-2.png" alt="H5 channel file structure" caption="Structure of a `*_channel.h5` file." >}}

### Target File Structure
{{< figure src="treeview-3.png" alt="H5 target file structure" caption="Structure of a `*_target.h5` file." >}}

## Available Scenarios

> [!NOTE]
> In general, each scenario was flown at a height of 15 m and 30 m **and** at a maximum velocity of 5 m/s and 11 m/s.

Below is the full list of available scenarios, grouped by flight height and target velocity.
Not every start/end point combination exists at every height and velocity — only the entries listed actually have measurement files.
Each scenario name can be passed directly to `downloader.py --scenario` (see [Getting Started]({{< relref "getting-started" >}})).

<input type="search" id="scenario-filter" placeholder="Filter scenarios, e.g. '3to4' or 'V11'…" style="width:100%; max-width:400px; margin-bottom:1rem; padding:0.4rem 0.6rem;" aria-label="Filter scenario tables">
<script>
document.getElementById('scenario-filter').addEventListener('input', function (e) {
  var q = e.target.value.trim().toLowerCase();
  document.querySelectorAll('.scenario-table tbody tr').forEach(function (row) {
    row.style.display = row.textContent.toLowerCase().includes(q) ? '' : 'none';
  });
});
</script>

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
