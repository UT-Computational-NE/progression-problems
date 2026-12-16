.. _progression_problems_msr_msre_problem_definitions_neutronics:

==========
Neutronics
==========

This section defines five neutronics progression-problem sets for the Molten-Salt Reactor
Experiment (MSRE). The sets progress from a two-dimensional stringer cell to a three-dimensional
full-core model, with the material and geometry variations specified in each set. Model inputs
come from the MSRE :ref:`System Specifications <progression_problems_msr_msre_system_specifications>`.
Unless a case specifies otherwise, use the nominal compositions in the
:ref:`Materials <progression_problems_msr_msre_materials>` section and set all material temperatures
to 900 K. The fuel-salt reference density is given in :numref:`table-fuel_salt-specs`.

.. admonition:: Recommended publication for citing
   :class: tip

   Gentry, C. A., et al., "Graphite-Moderated Molten Salt Reactor Progression Problems,"
   Proc. International Conference on Mathematics and Computational Methods Applied to
   Nuclear Science and Engineering (M&C 2025), Denver, CO, April 27–30, 2025,
   pp. 2113–2122. https://doi.org/10.13182/MC25-47178


Problem 1: 2D Stringer Cell
===========================

The first progression-problem set uses a two-dimensional radial model of the repeating
MSRE fuel cell. The cell is centered on a single graphite stringer and contains a half-channel
on each of its four faces, as shown in :numref:`figure-msre-problem-1-channel-shapes`.
Adjacent cells share each complete fuel-salt channel. This problem is intended to assess basic
geometric capabilities, mesh refinement requirements, and the influence of cross-section
libraries and cross-section processing via reaction-rate edits. As such, it provides a simple but
useful test of fundamental code capabilities.

All N-1 cases use the nominal stringer pitch in :numref:`table-msre_stringers`.
Only N-1.2 and N-1.6 change the nominal channel geometry. Variations N-1.2A and N-1.2B
replace the stadium with a circle and a square, respectively, while preserving the
flow area per channel, as shown in :numref:`figure-msre-problem-1-channel-shapes`.

The N-1.6 variations change the moderator-to-fuel volume ratio (MFR) by varying the
full channel width while holding the length of each straight side fixed. The radius
of each semicircular end is half the channel width. The resulting cross sections
are shown in :numref:`figure-msre-problem-1-moderator-ratios`.

.. _figure-msre-problem-1-channel-shapes:

.. figure:: /_static/images/msr/msre/N_1_flow_area_preserving_channel_shapes.png
   :align: center
   :width: 100%

   Stringer-cell cross sections with the nominal stadium channel (N-1.1), circular channel
   (N-1.2A), and square channel (N-1.2B), from left to right.

.. _figure-msre-problem-1-moderator-ratios:

.. figure:: /_static/images/msr/msre/N_1_alternative_moderator_to_fuel_volume_ratios.png
   :align: center
   :width: 100%

   Stringer-cell cross sections with moderator-to-fuel volume ratios of 1.744 (N-1.6A),
   6.98 (N-1.6B), and 13.96 (N-1.6C), from left to right.

.. table:: Problem 1 Definitions
   :name: table-msre-problem-1-definitions

   +---------+------------------------------------+-------------------------------------------------------------------------------------------+
   | Case ID | Problem Description                | Variations                                                                                |
   |         |                                    +----------------------+----------------------+----------------------+----------------------+
   |         |                                    | A                    | B                    | C                    | D                    |
   +=========+====================================+======================+======================+======================+======================+
   | N-1.1   | Nominal stringer cell              |                      |                      |                      |                      |
   +---------+------------------------------------+----------------------+----------------------+----------------------+----------------------+
   | N-1.2   | Equal-area channel shapes          | Circular,            | Square,              |                      |                      |
   |         |                                    | radius 0.956671 cm   | inradius 0.847827 cm |                      |                      |
   +---------+------------------------------------+----------------------+----------------------+----------------------+----------------------+
   | N-1.3   | U-235 enrichment                   | 5 wt%                | 10 wt%               | 19.75 wt%            |                      |
   +---------+------------------------------------+----------------------+----------------------+----------------------+----------------------+
   | N-1.4   | Fuel salt and graphite temperature | 300 K                | 600 K                | 1200 K               |                      |
   +---------+------------------------------------+----------------------+----------------------+----------------------+----------------------+
   | N-1.5   | Fuel-channel void fraction         | 10%                  | 20%                  | 40%                  | 80%                  |
   +---------+------------------------------------+----------------------+----------------------+----------------------+----------------------+
   | N-1.6   | Channel width and                  | 1.474 cm,            | 0.638 cm,            | 0.371 cm,            |                      |
   |         | moderator-to-fuel volume ratio     | MFR 1.744            | MFR 6.98             | MFR 13.96            |                      |
   +---------+------------------------------------+----------------------+----------------------+----------------------+----------------------+
   | N-1.7   | UF\ :sub:`4` mole fraction         | 1%                   | 2%                   | 4%                   | 6%                   |
   +---------+------------------------------------+----------------------+----------------------+----------------------+----------------------+
   | N-1.8   | Salt intrusion into graphite       | 0.5%                 | 1.0%                 |                      |                      |
   +---------+------------------------------------+----------------------+----------------------+----------------------+----------------------+

.. table:: Problem 1 Recommended Outputs

   +--------------------+----------------------------+
   | Output             | Subcategories              |
   +====================+============================+
   | k-eff              |   --                       |
   +--------------------+----------------------------+
   | Reaction Rates     |   One-Group / Multi-Group  |
   |                    +----------------------------+
   |                    |   Fission / Absorption     |
   |                    +----------------------------+
   |                    |   Macro / Micro            |
   |                    +----------------------------+
   |                    |   Global / Material-Wise   |
   +--------------------+----------------------------+
   | Flux Spectrum      |   Global / Material-Wise   |
   +--------------------+----------------------------+


Problem 2: 2D Multi-Stringer Cell
=================================

The second progression-problem set expands the radial stringer-cell model to a 19 × 19 array
of MSRE stringer positions. The central position contains a control channel and thimble.
:numref:`figure-msre-problem-2-geometry` shows the two radial configurations, with the
thimble empty in Case N-2.1 and the absorber cross section present in Case N-2.2. Use
:numref:`table-msre_control_rods` for the central-channel, thimble, and rod dimensions.
This set tests spatial resolution in a larger, heterogeneous lattice and provides a
reference for multi-stringer reduced-order models and radial power comparisons.

The variations in Case N-2.3 use the empty-thimble geometry and impose a common temperature for
all materials. The fuel-salt densities are the prescribed values estimated using the
expansion coefficient associated with :numref:`table-fuel_salt-specs`.
:numref:`table-msre-problem-2-definitions` gives the temperature and density pairs.

.. _figure-msre-problem-2-geometry:

.. figure:: /_static/images/msr/msre/N_2_multi_pin_cell_radial.png
   :align: center
   :width: 100%

   Radial multi-stringer cell with an empty thimble (N-2.1, left) and the control rod absorber
   present in the central thimble (N-2.2, right).

.. table:: Problem 2 Definitions
   :name: table-msre-problem-2-definitions

   +---------+---------------------------------------------+--------------------------------------------+
   | Case ID | Problem Description                         | Variations                                 |
   |         |                                             +--------------+--------------+--------------+
   |         |                                             | A            | B            | C            |
   +=========+=============================================+==============+==============+==============+
   | N-2.1   | Empty thimble with nominal                  |              |              |              |
   |         | material temperatures and fuel-salt density |              |              |              |
   +---------+---------------------------------------------+--------------+--------------+--------------+
   | N-2.2   | Rod inserted with nominal                   |              |              |              |
   |         | material temperatures and fuel-salt density |              |              |              |
   +---------+---------------------------------------------+--------------+--------------+--------------+
   | N-2.3   | Common material temperature and             | 722 K,       | 900 K,       | 1200 K,      |
   |         | fuel-salt density with an empty thimble     | 2.4154 g/cm3 | 2.3275 g/cm3 | 2.1792 g/cm3 |
   +---------+---------------------------------------------+--------------+--------------+--------------+

.. table:: Problem 2 Recommended Outputs

   +--------------------+----------------------------+
   | Output             | Subcategories              |
   +====================+============================+
   | k-eff              |   --                       |
   +--------------------+----------------------------+
   | Reaction Rates     |   One-Group / Multi-Group  |
   |                    +----------------------------+
   |                    |   Fission / Absorption     |
   |                    +----------------------------+
   |                    |   Macro / Micro            |
   |                    +----------------------------+
   |                    |   Global / Material-Wise   |
   +--------------------+----------------------------+
   | Flux Spectrum      |   Global / Material-Wise   |
   +--------------------+----------------------------+
   | Isotopic Inventory | Fuel salt / Rod absorber   |
   +--------------------+----------------------------+
   | Power Distribution |   2D radial distribution   |
   +--------------------+----------------------------+


Problem 3: 2D Full Core
=======================

The third progression-problem set uses a two-dimensional model of the full MSRE core.
All cases use nominal material conditions, except that the thermal shield water in
N-3.2A and N-3.2B remains at room temperature (see :numref:`table-thermal_shield-specs`).
Each of the four central lattice positions contains a control rod and thimble,
including the position occupied by the surveillance assembly in the MSRE. The
two radial configurations test the effects of including the structures outside the
graphite lattice on full-core transport and radial power.

Case N-3.1 (Core w/o Excore) models the graphite lattice and a stepped graphite reflector
one stringer pitch thick, as shown in :numref:`figure-msre-problem-3-core-only`. All four
rods are fully withdrawn in N-3.1. Case N-3.2 (Core w/ Excore) models the graphite lattice
and the circular radial regions specified in :numref:`table-core_excore_features`. These
regions include the core can, reactor vessel, cavity, insulation, and thermal shield.
Case N-3.2A uses all four rods fully withdrawn, as shown in
:numref:`figure-msre-problem-3-excore`. Case N-3.2B uses a radial cross section through
the absorber region with all four rods fully inserted. The thimbles remain in the model
in both variations. :numref:`table-msre-problem-3-definitions` summarizes the cases.

.. _figure-msre-problem-3-core-only:

.. figure:: /_static/images/msr/msre/N_3_full_core_jagged_radial.png
   :align: center
   :width: 85%

   Radial geometry for Case N-3.1 with a stepped graphite reflector.

.. _figure-msre-problem-3-excore:

.. figure:: /_static/images/msr/msre/N_3_full_core_excore_radial.png
   :align: center
   :width: 85%

   Radial geometry for Case N-3.2A with ex-core regions and all four rods fully withdrawn.

.. table:: Problem 3 Definitions
   :name: table-msre-problem-3-definitions

   +---------+---------------------+-----------------------------------------------------+
   | Case ID | Problem Description | Variations                                          |
   |         |                     +--------------------------+--------------------------+
   |         |                     | A                        | B                        |
   +=========+=====================+==========================+==========================+
   | N-3.1   | Core w/o Excore     |                          |                          |
   +---------+---------------------+--------------------------+--------------------------+
   | N-3.2   | Core w/ Excore      | All rods fully withdrawn | All rods fully inserted  |
   +---------+---------------------+--------------------------+--------------------------+

.. table:: Problem 3 Recommended Outputs

   +----------------------+----------------------------+
   | Output               | Subcategories              |
   +======================+============================+
   | k-eff                |   --                       |
   +----------------------+----------------------------+
   | Flux Spectrum        |   Global                   |
   +----------------------+----------------------------+
   | Power Distribution   |   2D radial distribution   |
   +----------------------+----------------------------+


Problem 4: 3D Multi-Stringer Cell
=================================

The fourth progression-problem set extends the 19 × 19 multi-stringer array into three
dimensions, with a control channel and thimble in the central position. The axial model
resolves the fuel-salt channels and accommodates the absorber stack at different
insertion depths, as illustrated in :numref:`figure-msre-problem-4-geometry`. This set
tests axial mesh refinement and provides a reference for reduced-order neutronics models.

Case N-4 uses nominal material conditions. The central control rod varies from 0%
withdrawn (fully inserted) to 100% withdrawn (fully withdrawn).
Withdrawal is measured as a fraction of the full rod travel in
:numref:`table-msre_control_rods`. The case is summarized in
:numref:`table-msre-problem-4-definitions`.

.. _figure-msre-problem-4-geometry:

.. figure:: /_static/images/msr/msre/N_4_multi_pin_cell.png
   :align: center
   :width: 60%

   Cutaway of the three-dimensional multi-stringer cell showing the central thimble and rod.

.. table:: Problem 4 Definitions
   :name: table-msre-problem-4-definitions

   +---------+---------------------------------+
   | Case ID | Problem Description             |
   +=========+=================================+
   | N-4     | Control Rod (0%-100% Withdrawn) |
   +---------+---------------------------------+

.. table:: Problem 4 Recommended Outputs

   +--------------------+----------------------------+
   | Output             | Subcategories              |
   +====================+============================+
   | k-eff              | --                         |
   +--------------------+----------------------------+
   | Flux Spectrum      | Global                     |
   +--------------------+----------------------------+
   | Power Distribution | 3D distribution            |
   +--------------------+----------------------------+
   | Rod Worths         | Differential / Integral    |
   +--------------------+----------------------------+


Problem 5: 3D Full Core
=======================

The fifth progression-problem set extends the full-core calculation into three dimensions.
Both cases use nominal material conditions, except that the thermal shield water in
N-5.2 remains at room temperature (see :numref:`table-thermal_shield-specs`).
As in Problem 3, both cases assign a control rod and thimble to each of the four
central lattice positions, including the MSRE surveillance position. The axial model
allows comparison of three-dimensional power distributions, control rod worths, and
point kinetics parameters.

Case N-5.1 (Core w/o Excore) models the graphite lattice and a stepped graphite reflector
two stringer pitches thick. All four control rods are fully withdrawn.
:numref:`figure-msre-problem-5-core-only` shows a cutaway of this configuration.

Case N-5.2 (Core w/ Excore) includes the core can, reactor vessel and its heads, cavity,
insulation, and thermal shield specified in :numref:`table-core_excore_features`. The
radial and axial arrangements are shown in :numref:`figure-msre_core_horizontal_cross_section`
and :numref:`figure-msre_core_vertical_cross_section`. All four control rods move
together from 0% withdrawn (all fully inserted) to 100% withdrawn (all fully withdrawn).
:numref:`table-msre-problem-5-definitions` summarizes both cases.

.. _figure-msre-problem-5-core-only:

.. figure:: /_static/images/msr/msre/N_5_full_core.png
   :align: center
   :width: 60%

   Cutaway of the three-dimensional core-only model for Case N-5.1.

.. table:: Problem 5 Definitions
   :name: table-msre-problem-5-definitions

   +---------+---------------------+-----------------------------------+
   | Case ID | Problem Description | Rod Configuration                 |
   +=========+=====================+===================================+
   | N-5.1   | Core w/o Excore     | All four rods fully withdrawn     |
   +---------+---------------------+-----------------------------------+
   | N-5.2   | Core w/ Excore      | All four rods (0%-100% withdrawn) |
   +---------+---------------------+-----------------------------------+


.. table:: Problem 5 Recommended Outputs

   +--------------------+----------------------------+
   | Output             | Subcategories              |
   +====================+============================+
   | k-eff              |   --                       |
   +--------------------+----------------------------+
   | Flux Spectrum      |   Global                   |
   +--------------------+----------------------------+
   | Power Distribution |   3D distribution          |
   +--------------------+----------------------------+
   | Rod Worths         |   Differential / Integral  |
   +--------------------+----------------------------+
   | PKE Parameters     |   Beta-effective /         |
   |                    |   Prompt Neutron           |
   |                    |   Generation Time          |
   +--------------------+----------------------------+


References
==========

.. [1] Robertson, R. C., "MSRE Design and Operations Report Part I: Description of Reactor Design",
       ORNL-TM-0728, Oak Ridge National Laboratory, Oak Ridge, Tennessee (1965),
       https://www.osti.gov/servlets/purl/4654707.


See Also
========

* :ref:`MSRE System Specifications <progression_problems_msr_msre_system_specifications>`
* :ref:`Python Tools for MSRE <python_tools_triga_msre>`
