---
title: Code Examples
weight: 50
description: >-
  Python code snippets for loading, plotting, and building PyTorch datasets
  from the ISAC UAV Dataset.
---

This page walks through the example scripts provided for working with the dataset.

> [!NOTE]
> All examples shown here are available in the repository under [`snippets/`](https://github.com/EMS-TU-Ilmenau/isac-uav-dataset/tree/main/snippets).

## How to use the dataset
We provide five examples for working with the dataset in the `snippets` folder.
- `snippets/uavdataset.py` demonstrates how to load the dataset from the `*.h5` files into Python. It provides the `UAVDataset` class used by all the other examples below.
- `snippets/plot_receiver.py` demonstrates how to use the `UAVDataset` class to plot a Delay-Doppler Map with the groundtruth of the UAV position for a single receiver.
- `snippets/plot_scenario.py` demonstrates how to use the `UAVDataset` class to plot a Delay-Doppler Map with the groundtruth of the UAV position for all three receivers.
- `snippets/plot_delay_doppler.ipynb` is a Jupyter notebook demonstrating the same Delay-Doppler Map plotting for a single receiver, with and without a simple clutter filter.
- `snippets/torch_dataset.py` demonstrates how to use the `UAVDataset` class to create a PyTorch `Dataset` for training a neural network.

### Example 1: Working with `*.h5`
To work with the scenarios, you can use the following `UAVDataset` class in Python.
```python
import h5py
import numpy as np
from dataclasses import dataclass, field

H5_CDATA = "Channel/FrequencyResponses/Data"
H5_TARGET_DELAY = "TargetParameters/Delay/Data"
H5_TARGET_DOPPLER = "TargetParameters/Doppler/Data"
H5_TXANTENNA = "AntennaPositions/PositionTx/Data"
H5_RXANTENNA = "AntennaPositions/PositionRx/Data"
H5_UAVPOSITIONS = "Positions/Data"

@dataclass
class UAVDataset:
    channelfile: str
    """The path to the channel file"""
    targetfile: str = None
    """The path to the target file"""
    channel: np.ndarray = field(init=False)
    """Property to store the channel data as a numpy array"""
    groundtruth: np.ndarray = field(init=False)
    """Property to store the delay and Doppler groundtruth of the UAV as a numpy array"""
    tx: np.ndarray = field(init=False)
    """Property to store the transmitter antenna positions as a numpy array"""
    rx: np.ndarray = field(init=False)
    """Property to store the receiver antenna positions as a numpy array"""
    uav: np.ndarray = field(init=False)
    """Property to store the UAV positions as a numpy array"""
    
    def __post_init__(self) -> None:
        # load channel, positions
        h5_channel = h5py.File(self.channelfile, "r")
        self.channel = np.array(h5_channel[H5_CDATA]).view(np.complex64).squeeze()
        self.groundtruth = np.concatenate(
            (
                np.array(h5_channel[H5_TARGET_DELAY]),
                np.array(h5_channel[H5_TARGET_DOPPLER]),
            ),
            axis=1,
        )
        self.tx = np.array(h5_channel[H5_TXANTENNA]).view(np.float64).squeeze()
        self.rx = np.array(h5_channel[H5_RXANTENNA]).view(np.float64).squeeze()
        
        if self.targetfile is not None:
            h5_target = h5py.File(self.targetfile, "r")
            self.uav = np.array(h5_target[H5_UAVPOSITIONS]).view(np.float64).squeeze()
        
        return

    def __str__(self) -> str:
        return f"""
           ---- Dataset Summary ----           
           Channel: \t\t{self.channel.shape}
           Groundtruth: \t{self.groundtruth.shape}
           Antenna Positions: \t{'Loaded' if self.tx is not None else 'Not Loaded'}
           UAV Positions: \t{'Loaded' if self.uav is not None else 'Not Loaded'}
           
           From Files: 
           \t - Channel: {self.channelfile}
           \t - Target: {self.targetfile}
           """

    def __len__(self) -> int:
        return self.channel.shape[0]

```

The provided `UAVDataset`-class can be used to load the dataset from the `*.h5` files into Python.
```python
channel_file = "1to2_H15_V11_VGH0_channel.h5"
target_file = "1to2_H15_V11_VGH0_target.h5"

dataset = UAVDataset(channel_file, target_file)
print(dataset)
```

Available properties are:
- `dataset.channel`: The channel dataset as a `numpy.ndarray` of shape `(n_snapshots, n_freq)`.
- `dataset.groundtruth`: The target groundtruth (delay, Doppler) as a `numpy.ndarray` of shape `(n_snapshots, 2)`.
- `dataset.tx`: Position of the Tx antenna (`numpy.ndarray`) with shape `(3,)`.
- `dataset.rx`: Position of the Rx antenna (`numpy.ndarray`) with shape `(3,)`.
- `dataset.uav`: Position of the UAV (`numpy.ndarray`) with shape `(n_snapshots, 3)`.

Check the implementation of the class in `snippets/uavdataset.py` to learn more about the available properties.

### Example 2: Plotting Delay-Doppler Map with UAV Groundtruth
A simple demonstration of the dataset is to plot the Delay-Doppler Map for a single or multiple receivers, using the `UAVDataset` class from Example 1.
Such an example can be found in `snippets/plot_receiver.py` and `snippets/plot_scenario.py` (a Jupyter notebook version, `snippets/plot_delay_doppler.ipynb`, is also available).

Here is an example for the `plot_receiver.py` script (creates 1 interactive plot):

```bash
python plot_receiver.py --channel-file 1to2_H15_V11_VGH0_channel.h5 --target-file 1to2_H15_V11_VGH0_target.h5
```

The result is an interactive plot with a slider on the left side.
A circle marks the UAV (computed from the RTK groundtruth).
{{< figure src="scenario_1to2_H15_V11_VGH0.png" alt="Delay-Doppler map with UAV groundtruth" caption="Delay-Doppler map with UAV groundtruth from `plot_receiver.py`." width="800" >}}

The same snapshot with a first-order pulse-pair difference applied suppresses the static clutter ridge at zero Doppler-shift:

{{< figure src="scenario_1to2_H15_V11_VGH0_clutter.png" alt="Delay-Doppler map with clutter subtraction applied" caption="Same snapshot with clutter subtraction (`filter_clutter=True`)." width="800" >}}

> [!NOTE]
> These examples use simple, lightweight processing (a rectangular/Hamming-windowed FFT and a first-order pulse-pair difference) to keep the snippets easy to follow. More advanced radar processing techniques — e.g. adaptive clutter cancellation, CFAR detection, or longer coherent integration — can substantially improve detection and estimation performance beyond what's shown here.

Here is an example for the `plot_scenario.py` script (creates 3 interactive plots):

```bash
python plot_scenario.py --scenario 1to2_H15_V11
```

**Note** that by default, the `plot_scenario.py` also applies a first-order pulse-pair difference (a simple MTI filter) to subtract static clutter.

### Example 3: Creating a PyTorch `Dataset`
The provided `UAVDataset`-class can be used to create a PyTorch `Dataset` for training a neural network.
```python
class TorchDataset(Dataset):
    def __init__(self, dataset: UAVDataset, t_window: int = 100, return_uavpos: bool = False):
        self.dataset = dataset
        self.t_window = t_window
        self.return_uavpos = return_uavpos
        
        if return_uavpos and self.dataset.uav is None:
            raise ValueError("UAV Positions not loaded!")
        
        return
    
    def __getitem__(self, idx: int) -> [torch.Tensor, torch.Tensor]:
        if self.return_uavpos:
            return (
                torch.from_numpy(self.dataset.channel[idx: idx + self.t_window]), 
                torch.from_numpy(self.dataset.groundtruth[idx + self.t_window // 2]),
                torch.from_numpy(self.dataset.uav[idx + self.t_window // 2])
            )
        else:
            return (
                torch.from_numpy(self.dataset.channel[idx: idx + self.t_window]), 
                torch.from_numpy(self.dataset.groundtruth[idx + self.t_window // 2]),
            )
    
    def __len__(self) -> int:
        return len(self.dataset)- self.t_window//2
    
    def __str__(self) -> str:
        return str(self.dataset)
```

To create a `DataLoader` with complex baseband and delay-doppler groundtruth, e.g., use:
```python
dataset = UAVDataset(channel_file)
dataloader = DataLoader(
  TorchDataset(dataset), 
  batch_size=16, 
  shuffle=True,
)
```

To create a `DataLoader` with complex baseband, delay-doppler groundtruth, and UAV positions, e.g., use:
```python
dataset = UAVDataset(channel_file, target_file)
dataloader = DataLoader(
  TorchDataset(dataset, return_uavpos=True), 
  batch_size=16, 
  shuffle=True,
)
```

Check the provided file `snippets/torch_dataset.py` to learn more about the available options.
