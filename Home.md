# Working with linefinder Data

## Particle Tracks Data ##

### Loading Data ###

```python

import h5py
f = h5py.File( 'path_to_data/ptracks_example.hdf5', 'r' )
```

### Description of keys ###

* `ID` is particle ID.
* `ChildID` is particle Child ID.
* `Ptype` is particle type (usually an integer).
* `Den` is baryonic number density in cgs.
* `M` is mass in solar masses.
* `P` is position in physical kpc.
* `SFR` is star formation rate in solar masses/year.
* `T` is temperature in kelvin.
* `V` is velocity in peculiar km/s.
* `Z` is metal mass fraction in solar units.
* `redshift` is, well, redshift.
* `snum` is snapshot number.
* `parameters` are the parameters the pathfinding was done with.

### Very Basic Analysis ###

Get the IDs of all the particles that were tracked.

```python

f['ID'][...]
```

Get the snapshots used when compiling the data.

```python

f['snum'][...]
```

Get the density of particle with index 10 at every snapshot.

```python
f['Den'][...][10]
```

Get the density of all particles at the latest snapshot.

```python

f['Den'][...][:,0]
```

Get the parameters the particle tracking was done with.

```python

for key in f['parameters'].attrs.keys():
  print '{} = {}'.format( key, f['parameters'].attrs[key] )
```

The versions of the code that the pathfinding was run with, along with relevant cosmological constants, are stored in the `.hdf5` attributes.

```python

f.attrs.keys()
```

