.. _progression_problems_msr_msre_system_specifications:

=====================
System Specifications
=====================

This section describes the reactor geometry and materials used in the Molten-Salt Reactor
Experiment (MSRE) progression problems.

The MSRE is a graphite-moderated molten fluoride salt research reactor developed at Oak
Ridge National Laboratory. A simplified flowsheet of the reactor system and its major components
is shown in :numref:`figure-msre-flow-diagram`. The primary salt, which contains dissolved
uranium fluoride, serves as both the fuel and the primary coolant. The primary loop circulates
fuel salt through the reactor vessel, fuel pump, and heat exchanger. In the heat exchanger,
the fuel salt transfers heat to a separate, unfueled fluoride salt that carries the heat
to an air-cooled radiator (Ref. 1_).

The detailed specifications that follow are derived primarily from the MSRE Design and
Operations Report (Ref. 1_) and the MSRE Benchmark Evaluation (Ref. 2_).

.. _figure-msre-flow-diagram:

.. figure:: /_static/images/msr/msre/msre_flow_diagram.png
   :align: center
   :width: 60%

   MSRE Flow Diagram (Ref. 1_)

Reactor Features
================

The reactor, shown in :numref:`figure-msre_reactor`, consists of a vessel that houses a
core can containing a close-packed array of vertical graphite stringers that serve as the
neutron moderator. During normal operation, fuel salt enters through a ring-shaped flow
distributor near the top of the vessel, flows down through the annulus between the vessel
wall and the core can, and then rises through stadium-shaped channels formed by adjacent
stringers. Near the center of the core, control rods move within thimbles (Refs. 1_, 2_, and 3_).

.. _figure-msre_reactor:

.. figure:: /_static/images/msr/msre/msre_reactor.png
   :align: center
   :width: 60%

   MSRE Reactor (Ref. 1_)


Graphite Stringers
------------------

The graphite moderator consists of vertical, unclad stringers arranged on a square lattice.
A standard stringer has a longitudinal groove centered on each of its four faces. Opposing
grooves on two adjacent stringers form one fuel-salt channel centered on their shared face.
The assembled channel has a stadium-shaped cross section with straight sides and semicircular
ends. :numref:`figure-msre_stringers` shows the typical stringer arrangement in plan
view. The geometry specifications for the progression problems are given in
:numref:`table-msre_stringers`.

.. _figure-msre_stringers:

.. figure:: /_static/images/msr/msre/msre_stringers.png
   :align: center
   :width: 60%

   MSRE Stringers (Ref. 1_)

.. table:: Stringer Specifications
   :name: table-msre_stringers

   +-----------+--------------+----------+--------------------+
   | Component | Property     | Value    | Reference          |
   +===========+==============+==========+====================+
   | Block     | Pitch (cm)   | 5.08     | Ref. 2_, pg. 7     |
   |           +--------------+----------+--------------------+
   |           | Length (cm)  | 170.027  | Ref. 2_, Table 3.1 |
   |           +--------------+----------+--------------------+
   |           | Material     | Graphite | Ref. 2_, pg. 7     |
   +-----------+--------------+----------+--------------------+
   | Stadium   | Width (cm)   | 1.016    | Ref. 2_, pg. 7     |
   | Channel   +--------------+----------+--------------------+
   |           | Length (cm)  | 3.048    | Ref. 2_, pg. 7     |
   +-----------+--------------+----------+--------------------+

At the core periphery, the stringers are clipped where they intersect the
circular boundary of the graphite lattice. Some peripheral stringers have fuel channels
on only selected faces, and some square stringers have no fuel channels.
:numref:`figure-msre_core_periphery_stringers` shows the clipped outlines and identifies
which channel faces are closed in one quadrant of the core (Ref. 2_, Fig. 3.6).

.. _figure-msre_core_periphery_stringers:

.. figure:: /_static/images/msr/msre/msre_core_periphery_stringers.png
   :align: center
   :width: 100%

   Peripheral stringers and channel closures in the North-East core quadrant
   (Ref. 2_, Fig. 3.6).


Control Rods
------------

The MSRE has control rods in thimbles at lattice positions near the
center of the core, as shown in :numref:`figure-msre_control_rods`. Each INOR-8 thimble
sits in a cylindrical channel in the graphite lattice. Fuel salt fills the clearance outside
the thimble, and nitrogen-oxygen cooling gas occupies the space around the rod inside it.
The thimble tip elevation in :numref:`table-msre_control_rods` is measured from the
bottom of the support lattice (Refs. 1_, 2_).

Each rod consists of a stack of annular poison elements threaded onto a flexible hose,
which allows the rod to pass through bends in the thimble. The poison is a ceramic
mixture of gadolinium oxide and aluminum oxide sealed between inner and outer Inconel
shells, with helium filling the enclosed voids. The table gives the radial dimensions
of the ceramic and shells. The poison section length is the axial length of the full
element stack, and the travel distance is the displacement between the fully inserted
and fully withdrawn rod positions (Refs. 1_, 2_, and 3_).

.. _figure-msre_control_rods:

.. figure:: /_static/images/msr/msre/msre_control_rods.png
   :align: center
   :width: 60%

   MSRE Control Rods (Ref. 1_)


.. table:: Control Rod Specifications
   :name: table-msre_control_rods

   +-----------+-------------------------------------+---------------------------------------------------------+--------------------------+
   | Component | Property                            | Value                                                   | Reference                |
   +===========+=====================================+=========================================================+==========================+
   | Channel   | Radius (cm)                         | 3.1992                                                  | Ref. 2_, Figure 3.4      |
   +-----------+-------------------------------------+---------------------------------------------------------+--------------------------+
   | Thimble   | Outer Radius (cm)                   | 2.54                                                    | Ref. 2_, pg. 10          |
   |           +-------------------------------------+---------------------------------------------------------+--------------------------+
   |           | Thickness (cm)                      | 0.1651                                                  | Ref. 2_, pg. 10          |
   |           +-------------------------------------+---------------------------------------------------------+--------------------------+
   |           | Thimble Tip Location (cm)           | z = 2 blocks × 1″/block + 0.5″ (above blocks) = 6.35 cm | Ref. 1_, pg. 79 & pg 107 |
   |           +-------------------------------------+---------------------------------------------------------+--------------------------+
   |           | Material                            | INOR-8                                                  | Ref. 1_, Section 5.3.5.2 |
   |           +-------------------------------------+---------------------------------------------------------+--------------------------+
   |           | Fill Material                       | N2-O2 Gas                                               | Ref. 1_, Section 5.3.5.2 |
   +-----------+-------------------------------------+---------------------------------------------------------+--------------------------+
   | Poison    | Inner Radius (cm)                   | 1.0668                                                  | Ref. 1_, Table 5.4       |
   |           +-------------------------------------+---------------------------------------------------------+--------------------------+
   |           | Outer Radius (cm)                   | 1.3716                                                  | Ref. 1_, Table 5.4       |
   |           +-------------------------------------+---------------------------------------------------------+--------------------------+
   |           | Inner Shell Inner Radius (cm)       | 1.0033                                                  | Ref. 1_, Table 5.4       |
   |           +-------------------------------------+---------------------------------------------------------+--------------------------+
   |           | Outer Shell Outer Radius (cm)       | 1.4478                                                  | Ref. 1_, Table 5.4       |
   |           +-------------------------------------+---------------------------------------------------------+--------------------------+
   |           | Inner / Outer Shell Thickness (cm)  | 0.0508                                                  | Ref. 1_, Table 5.4       |
   |           +-------------------------------------+---------------------------------------------------------+--------------------------+
   |           | Meat Material                       | Gd₂O₃-Al₂O₃                                             | Ref. 1_, Table 5.4       |
   |           +-------------------------------------+---------------------------------------------------------+--------------------------+
   |           | Shell Material                      | Inconel                                                 | Ref. 1_, Table 5.4       |
   |           +-------------------------------------+---------------------------------------------------------+--------------------------+
   |           | Fill Gas                            | Helium                                                  | Ref. 3_, pg. 6           |
   |           +-------------------------------------+---------------------------------------------------------+--------------------------+
   |           | Length (cm)                         | 150.7744                                                | Ref. 1_, Table 5.4       |
   |           +-------------------------------------+---------------------------------------------------------+--------------------------+
   |           | Travel Distance (cm)                | 129.54                                                  | Ref. 1_, Table 5.4       |
   +-----------+-------------------------------------+---------------------------------------------------------+--------------------------+


Core / Ex-Core Feature
----------------------

The core graphite lattice sits inside a cylindrical INOR-8 core can, with a narrow
salt-filled bypass gap between the lattice and the can. The annulus between the can
and the INOR-8 reactor vessel forms the downcomer that carries inlet salt to the
lower plenum. The vessel's torispherical upper and lower heads enclose the plenums
above and below the core.

The reactor cavity lies between the vessel and the insulation and is represented as
air in the progression problems. Its floor and ceiling elevations are measured from
the bottom of the horizontal graphite support lattice, which defines :math:`z = 0`.
Careytemp 1600 (vermiculite) insulation lines the sides, top, and bottom of the
cavity. The progression problems model the insulation as pure silica at the bulk
density of Careytemp 1600 (see :numref:`table-msre-insulation-specs`).

The thermal shield surrounds the insulated cavity and attenuates neutrons and gamma
rays escaping the vessel. Its inner and outer Type 304 stainless steel shells enclose
steel balls, with cooling water circulating through the spaces between them. The
progression problems model the region between the shells as pure water at room
temperature (see :numref:`table-thermal_shield-specs`).

:numref:`figure-msre_core_horizontal_cross_section` and
:numref:`figure-msre_core_vertical_cross_section` illustrate the radial and axial arrangements
of the reactor region, with geometric specifications provided in :numref:`table-core_excore_features`.

.. _figure-msre_core_horizontal_cross_section:

.. figure:: /_static/images/msr/msre/msre_core_horizontal_cross_section.png
   :align: center
   :width: 60%

   Horizontal cross section at the flow distributor centerline (Ref. 2_, Fig. 3.2).

.. _figure-msre_core_vertical_cross_section:

.. figure:: /_static/images/msr/msre/msre_core_vertical_cross_section.png
   :align: center
   :width: 60%

   Vertical cross section offset by one stringer pitch to show the control rods
   (Ref. 2_, Fig. 3.3).


.. table:: Core / Ex-Core Feature Specifications
   :name: table-core_excore_features

   +-----------------+--------------------------+--------------------------------+--------------------+
   | Component       | Property                 | Value                          | Reference          |
   +=================+==========================+================================+====================+
   | Core            | Nominal Radius (cm)      | 70.168                         | Ref. 2_, Table 3.1 |
   +-----------------+--------------------------+--------------------------------+--------------------+
   | Core Can        | Inner Radius (cm)        | 70.485                         | Ref. 2_, Table 3.1 |
   |                 +--------------------------+--------------------------------+--------------------+
   |                 | Thickness (cm)           | 0.635                          | Ref. 2_, Table 3.1 |
   |                 +--------------------------+--------------------------------+--------------------+
   |                 | Material                 | INOR-8                         | Ref. 2_, pg. 7     |
   +-----------------+--------------------------+--------------------------------+--------------------+
   | Vessel          | Inner Radius (cm)        | 73.66                          | Ref. 2_, Table 3.1 |
   |                 +--------------------------+--------------------------------+--------------------+
   |                 | Thickness (cm)           | 2.54                           | Ref. 2_, Table 3.1 |
   |                 +--------------------------+--------------------------------+--------------------+
   |                 | Bottom Head to Top Head  | 233.9                          | Ref. 2_, pg. 7     |
   |                 | Height (cm)              |                                |                    |
   |                 +--------------------------+--------------------------------+--------------------+
   |                 | Top and Bottom           | Torispherical ASME             | Ref. 4_, pg. 14, 25|
   |                 | Head Type                | flanged and dished             |                    |
   |                 +--------------------------+--------------------------------+--------------------+
   |                 | Head Inner Diameter (cm) | 147.32                         | Ref. 2_, pg. 7     |
   |                 +--------------------------+--------------------------------+--------------------+
   |                 | Material                 | INOR-8                         | Ref. 2_, pg. 7     |
   +-----------------+--------------------------+--------------------------------+--------------------+
   | Reactor         | Height (cm)              | 237.846 + 74.574 = 312.42 cm   | Ref. 2_, Fig. 3.3  |
   | Cavity          +--------------------------+--------------------------------+--------------------+
   |                 | Floor Location (cm)      | z = -74.574                    | Ref. 2_, Fig. 3.3  |
   |                 +--------------------------+--------------------------------+--------------------+
   |                 | Fill Material            | Air                            | Assumed            |
   +-----------------+--------------------------+--------------------------------+--------------------+
   | Insulation      | Inner Radius (cm)        | 102.87                         | Ref. 2_, Fig. 3.2  |
   |                 +--------------------------+--------------------------------+--------------------+
   |                 | Thickness (cm)           | 15.24                          | Ref. 2_, Fig. 3.2  |
   |                 +--------------------------+--------------------------------+--------------------+
   |                 | Material                 | Careytemp 1600                 | Ref. 1_, pg. 132   |
   |                 |                          | (Vermiculite)                  | Ref. 2_, pg. 13    |
   +-----------------+--------------------------+--------------------------------+--------------------+
   | Inner Shell     | Thickness (cm)           | 2.54                           | Ref. 2_, Fig. 3.2  |
   |                 +--------------------------+--------------------------------+--------------------+
   |                 | Material                 | 304-SS                         | Ref. 1_, pg. 125   |
   +-----------------+--------------------------+--------------------------------+--------------------+
   | Thermal Shield  | Thickness (cm)           | 35.56                          | Ref. 2_, Fig. 3.2  |
   |                 +--------------------------+--------------------------------+--------------------+
   |                 | Material                 | 125 Tons of Steel Balls        | Ref. 2_, pg. 4     |
   |                 |                          | and Circulating water          |                    |
   +-----------------+--------------------------+--------------------------------+--------------------+
   | Outer Shell     | Thickness (cm)           | 2.54                           | Ref. 2_, Fig. 3.2  |
   |                 +--------------------------+--------------------------------+--------------------+
   |                 | Material                 | 304-SS                         | Ref. 1_, pg. 125   |
   +-----------------+--------------------------+--------------------------------+--------------------+

.. _progression_problems_msr_msre_materials:

Materials
=========

Unless a case specifies otherwise, use the nominal material compositions in the
following tables. The tables report mole percent (mol%), weight percent (wt%),
or volume percent (vol%) as indicated. A balance entry accounts for the remainder
of the mixture.

.. table:: Fuel Salt Specifications
   :name: table-fuel_salt-specs

   +------------------------------+-----------------+---------------------+
   | Property                     | Value           | Reference           |
   +==============================+=================+=====================+
   | Density (g/cc)               | 2.3275          | Ref. 2_, Table 4.4  |
   | at 911.15 K                  |                 |                     |
   +------------------------------+--------+--------+---------------------+
   | Composition                  | LiF    | 64.88  | Ref. 2_, pg 28      |
   + (Molecule, mol%)             +--------+--------+                     +
   |                              | BeF₂   | 29.27  |                     |
   +                              +--------+--------+                     +
   |                              | ZrF₄   |  5.06  |                     |
   +                              +--------+--------+                     +
   |                              | UF₄    |  0.79  |                     |
   +------------------------------+--------+--------+---------------------+
   | Uranium Enrichments          | 234    | 0.320  | Ref. 2_, Table 3.3  |
   + (Isotope Number, wt%)        +--------+--------+                     +
   |                              | 235    | 31.355 |                     |
   +                              +--------+--------+                     +
   |                              | 236    | 0.132  |                     |
   +                              +--------+--------+                     +
   |                              | 238    | 68.193 |                     |
   +------------------------------+--------+--------+---------------------+
   | Li-7 Enrichment (wt%)        | 99.995          | Ref. 2_, pg 28      |
   +------------------------------+-----------------+---------------------+
   | Expansion Coefficient (°F⁻¹) | −1.18 × 10⁻⁴    | Ref. 2_, pg 31      |
   +------------------------------+-----------------+---------------------+
   | Liquidus Temperature (K)     | 722.039         | Ref. 1_, Table 2.1  |
   +------------------------------+-----------------+---------------------+
   | Notes:                       | If desired, users may make use of the |
   |                              | Uranium enrichment relationships      |
   |                              | defined in Ref. 5_ equations 4 and 5  |
   +------------------------------+---------------------------------------+



.. table:: Graphite Specifications
   :name: table-msre-graphite-specs

   +------------------------+-----------------+----------------------------+
   | Property               | Value           | Reference                  |
   +========================+=================+============================+
   | Density (g/cc)         | 1.86            | Ref. 2_, Table 4.4         |
   +------------------------+-----------------+----------------------------+
   | Salt absorption (vol%) | 0.2             | Ref. 2_, Table 3.6         |
   | at 150 psig            |                 |                            |
   +------------------------+-----------------+----------------------------+
   | Boron (wt%)            | 0.00008         | Ref. 2_, Table 3.6         |
   +------------------------+-----------------+----------------------------+
   | Notes:                 | Only boron impurities are considered here    |
   |                        | with all other impurities ignored            |
   +------------------------+----------------------------------------------+


.. table:: Poison Specifications
   :name: table-poison-specs

   +------------------+-----------------+----------------------------+
   | Property         | Value           | Reference                  |
   +==================+=================+============================+
   | Density (g/cc)   | 5.873           | Ref. 2_, Table 4.4         |
   +------------------+---------+-------+----------------------------+
   | Composition      | Gd₂O₃   | 70.0  | Ref. 2_, Table 4.4, pg 10  |
   + (Molecule, wt%)  +---------+-------+                            +
   |                  | Al₂O₃   | 30.0  |                            |
   +------------------+---------+-------+----------------------------+


.. table:: INOR-8 Specifications
   :name: table-inor8-specs

   +-----------------+---------------+--------------------------------+
   | Property        | Value         | Reference                      |
   +=================+===============+================================+
   | Density (g/cc)  | 8.7745        | Ref. 2_,  Table 4.4            |
   +-----------------+------+--------+--------------------------------+
   | Composition     | Ni   | 68.0   | Ref. 2_, Table 2.3, Table 4.4  |
   + (Element, wt%)  +------+--------+                                +
   |                 | Mo   | 17.0   |                                |
   +                 +------+--------+                                +
   |                 | Cr   | 7.0    |                                |
   +                 +------+--------+                                +
   |                 | Fe   | 5.0    |                                |
   +                 +------+--------+                                +
   |                 | C    | 0.06   |                                |
   +                 +------+--------+                                +
   |                 | Ti   | 0.2045 |                                |
   +                 +------+--------+                                +
   |                 | Al   | 0.2045 |                                |
   +                 +------+--------+                                +
   |                 | S    | 0.016  |                                |
   +                 +------+--------+                                +
   |                 | Mn   | 0.818  |                                |
   +                 +------+--------+                                +
   |                 | Si   | 0.818  |                                |
   +                 +------+--------+                                +
   |                 | Cu   | 0.286  |                                |
   +                 +------+--------+                                +
   |                 | B    | 0.008  |                                |
   +                 +------+--------+                                +
   |                 | W    | 0.409  |                                |
   +                 +------+--------+                                +
   |                 | P    | 0.012  |                                |
   +                 +------+--------+                                +
   |                 | Co   | 0.164  |                                |
   +-----------------+------+--------+--------------------------------+

.. table:: SS-304 Specifications
   :name: table-ss304-specs

   +-----------------+--------------+-------------------------------------------+
   | Property        | Value        | Reference                                 |
   +=================+==============+===========================================+
   | Density (g/cc)  | 7.90         | Ref. 6_, SS-304 Physical Properties Table |
   +-----------------+----+---------+-------------------------------------------+
   | Composition     | C  | 0.08    | Ref. 6_, SS-304 Chemical Analysis Table   |
   + (Element, wt%)  +----+---------+                                           +
   |                 | Mn | 2.00    |                                           |
   +                 +----+---------+                                           +
   |                 | P  | 0.045   |                                           |
   +                 +----+---------+                                           +
   |                 | S  | 0.030   |                                           |
   +                 +----+---------+                                           +
   |                 | Si | 0.75    |                                           |
   +                 +----+---------+                                           +
   |                 | Cr | 20.0    |                                           |
   +                 +----+---------+                                           +
   |                 | Ni | 10.5    |                                           |
   +                 +----+---------+                                           +
   |                 | N  | 0.10    |                                           |
   +                 +----+---------+                                           +
   |                 | Fe | Balance |                                           |
   +-----------------+----+---------+-------------------------------------------+

.. table:: SS-316H Specifications
   :name: table-ss316h-specs

   +-----------------+--------------+--------------------------------------------+
   | Property        | Value        | Reference                                  |
   +=================+==============+============================================+
   | Density (g/cc)  | 8.00         | Ref. 6_, SS-316H Physical Properties Table |
   +-----------------+----+---------+--------------------------------------------+
   | Composition     | Cr | 18.0    | Ref. 6_, SS-316H Chemical Analysis Table   |
   + (Element, wt%)  +----+---------+                                            +
   |                 | Ni | 14.0    |                                            |
   +                 +----+---------+                                            +
   |                 | Mo | 3.0     |                                            |
   +                 +----+---------+                                            +
   |                 | C  | 0.10    |                                            |
   +                 +----+---------+                                            +
   |                 | Mn | 2.0     |                                            |
   +                 +----+---------+                                            +
   |                 | P  | 0.045   |                                            |
   +                 +----+---------+                                            +
   |                 | S  | 0.030   |                                            |
   +                 +----+---------+                                            +
   |                 | Si | 0.750   |                                            |
   +                 +----+---------+                                            +
   |                 | Fe | Balance |                                            |
   +-----------------+----+---------+--------------------------------------------+


.. table:: Inconel Specifications
   :name: table-inconel-specs

   +-----------------+--------------+--------------------------------------------+
   | Property        | Value        | Reference                                  |
   +=================+==============+============================================+
   | Density (g/cc)  | 8.19         | Ref. 7_, Special Metals INCONEL Alloy 718  |
   +-----------------+----+---------+--------------------------------------------+
   | Composition     | Al | 0.80    | Ref. 7_, Special Metals INCONEL Alloy 718  |
   + (Element, wt%)  +----+---------+                                            +
   |                 | B  | 0.006   |                                            |
   +                 +----+---------+                                            +
   |                 | C  | 0.08    |                                            |
   +                 +----+---------+                                            +
   |                 | Cr | 21.0    |                                            |
   +                 +----+---------+                                            +
   |                 | Co | 1.0     |                                            |
   +                 +----+---------+                                            +
   |                 | Cu | 0.30    |                                            |
   +                 +----+---------+                                            +
   |                 | Fe | 17.0    |                                            |
   +                 +----+---------+                                            +
   |                 | Mn | 0.35    |                                            |
   +                 +----+---------+                                            +
   |                 | Mo | 3.3     |                                            |
   +                 +----+---------+                                            +
   |                 | Ni | Balance |                                            |
   +                 +----+---------+                                            +
   |                 | Nb | 5.5     |                                            |
   +                 +----+---------+                                            +
   |                 | P  | 0.015   |                                            |
   +                 +----+---------+                                            +
   |                 | Si | 0.35    |                                            |
   +                 +----+---------+                                            +
   |                 | S  | 0.015   |                                            |
   +                 +----+---------+                                            +
   |                 | Ti | 1.15    |                                            |
   +-----------------+----+---------+--------------------------------------------+


.. table:: Air
   :name: table-msre-air-specs

   +------------------+--------------+--------------------+
   | Property         | Value        | Reference          |
   +==================+==============+====================+
   | Density (g/cc)   | 0.0012       | Ref. 8_, Section 1 |
   +------------------+----+---------+--------------------+
   | Composition      | N  | 78.08   | Ref. 8_, Table 1   |
   + (Element, mol%)  +----+---------+                    +
   |                  | O  | 20.95   |                    |
   +                  +----+---------+                    +
   |                  | Ar | Balance |                    |
   +------------------+----+---------+--------------------+
   | Notes:           | Simplifying all remaining trace   |
   |                  | elements into Argon               |
   +------------------+-----------------------------------+

.. table:: N2-O2 Gas
   :name: table-n2o2-specs

   +------------------+--------------+--------------------+
   | Property         | Value        | Reference          |
   +==================+==============+====================+
   | Density (g/cc)   | 0.001146     | Calculated using   |
   |                  |              | CoolProp, Ref. 9_  |
   +------------------+----+---------+--------------------+
   | Composition      | N  | 95.0    | Ref. 1_, pg 112    |
   + (Element, wt%)   +----+---------+                    +
   |                  | O  | 5.0     |                    |
   +------------------+----+---------+--------------------+
   | Notes:           | Calculated at 300 K and 1 atm     |
   +------------------+-----------------------------------+


.. table:: Helium
   :name: table-helium-specs

   +------------------+--------------+--------------------+
   | Property         | Value        | Reference          |
   +==================+==============+====================+
   | Density (g/cc)   | 0.0001625    | Calculated using   |
   |                  |              | CoolProp, Ref. 9_  |
   +------------------+--------------+--------------------+
   | Notes:           | Calculated at 300 K and 1 atm     |
   +------------------+-----------------------------------+


.. table:: Vermiculite (Careytemp 1600 Insulation)
   :name: table-msre-insulation-specs

   +----------------+----------+-------------------------+
   | Property       | Value    | Reference               |
   +================+==========+=========================+
   | Density (g/cc) | 0.160185 | Ref. 10_, p. 12         |
   +----------------+----------+-------------------------+
   | Composition    | SiO₂     | Ref. 1_, pg 218         |
   +----------------+----------+-------------------------+
   | Notes:         | Pure silica at the bulk density    |
   |                | of the insulation (10 lb/ft³).     |
   +----------------+------------------------------------+

.. table:: Thermal Shield
   :name: table-thermal_shield-specs

   +----------------+--------+---------------------------+
   | Property       | Value  | Reference                 |
   +================+========+===========================+
   | Density (g/cc) | 1.0    | Approximate               |
   +----------------+--------+---------------------------+
   | Composition    | H₂O    | Ref. 2_, pg 4             |
   +----------------+--------+---------------------------+
   | Notes:         | Ignoring steel balls and treating  |
   |                | as pure water at room temperature  |
   +----------------+------------------------------------+

References
==========

.. [1] Robertson, R. C., “MSRE Design and Operations Report Part I: Description of Reactor Design”,
       ORNL-TM-0728, Oak Ridge National Laboratory, Oak Ridge, Tennessee (1965),
       https://www.osti.gov/servlets/purl/4654707.

.. [2] Fratoni, M., et. al., "Molten Salt Reactor Experiment Benchmark Evaluation (Project 16-10240)",
       United States, (2020) https://www.osti.gov/servlets/purl/1617123

.. [3] Tolson, T. M., Taboada A., “MSRE Control Elements: Manufacture, Inspection, Drawings, and
       Specifications”, ORNL-4123, Oak Ridge National Laboratory, Oak Ridge, Tennessee (1967).
       https://moltensalt.org/references/static/downloads/pdf/ORNL-4123.pdf

.. [4] Kedl, R. J., "Fluid Dynamic Studies of the Molten-Salt Reactor Experiment (MSRE) Core",
       ORNL-TM-3229, Oak Ridge National Laboratory, Oak Ridge, Tennessee (1970),
       https://www.osti.gov/biblio/4080377

.. [5] Palmtag, S., "VERAIn User's Manual", ORNL/SPR-2022-2509, VERA: Virtual Environment for
       Reactor Applications, (2022) https://info.ornl.gov/sites/publications/Files/Pub179530.pdf

.. [6] Sandmeyer Steel Company, accessed June 4, 2024, https://www.sandmeyersteel.com.

.. [7] MatWeb: Material Property Data accessed June 4, 2024, https://www.matweb.com/

.. [8] Picard, A., et al., "Revised formula for the density of moist air (CIPM-2007)",Metrologia,
       45, pg 149-155. (2008) https://www.nist.gov/system/files/documents/calibrations/CIPM-2007.pdf

.. [9] Bell, Ian H., Wronski, Jorrit, Quoilin, Sylvain, and Lemort, Vincent.
       “Pure and Pseudo-pure Fluid Thermophysical Property Evaluation and the Open-Source
       Thermophysical Property Library CoolProp.” Industrial & Engineering Chemistry Research,
       volume 53, number 6, pages 2498-2508, 2014

.. [10] Haubenreich, P. N., "Tritium in the MSRE: Calculated Production Rates and Observed Amounts",
        ORNL-CF-70-2-7, Oak Ridge National Laboratory, Oak Ridge, Tennessee (1970),
        https://www.osti.gov/servlets/purl/1411211.
