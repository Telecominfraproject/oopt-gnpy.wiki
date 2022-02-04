# Topology layering

There are at least two views of the network.

One "NE" might consist of e.g. a ROADM in city A, and a TXP in a city B.

## functional/logical

"NE" refers to a single managed entity.
It consists of 1+ GNPy-level elements.
No geographical/physical locations are tracked at this layer.
No matter whether "ROADM" is the complete "switching thingy" or "just a Line degree", it's one GNPy-level element here.

1) GNPy elements: TXPs, Amps, ROADMs
2) NEs

## geographical

Physical location of the equipment.
No functional things in this layer.

1) GNPy elements
2) PoPs
3) Cities