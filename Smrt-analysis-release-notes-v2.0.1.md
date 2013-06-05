### New Features

* Now includes Quiver training for DNA/Polymerase P4.

* Now includes modification detection using the P4/C2 combination with an updated in silico control.

* Modification identification of 6-methyladenine (6-mA) and 4-methylcytosine (4-mC) is also supported, and is expected to have equivalent performance to previous chemistry releases.

* Modification identification of 5-methylcytosine (5-mC) using TET treated samples is also supported. However, due to a limited training dataset, this application is not yet optimized for the P4/C2 combination. Future releases of the software are expected to have improved TET-converted 5-mC identification as the _in silico_ control is updated with additional training data.

### Known Issues

*  The case-control run scenario for the ``RS_BaseModification`` protocol is not functional. The _in silico_ use case is still supported.  