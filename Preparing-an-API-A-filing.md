The API/A filing is the first step to file for new satellite frequencies. The procedure shown here focuses on the frequency filing for satellites operating in the [Amateur Radio service](https://en.wikipedia.org/wiki/Amateur_radio_frequency_allocations#Space_operations) and it incorporates the changes from [WRC-19](https://www.iafastro.org/assets/files/static/committees/am-wrc-19-outcome-iaf-20.pdf).

# Required software

* [Space Caps v9](https://www.itu.int/en/ITU-R/software/Pages/spacecap.aspx): required to create the necessary .mdb file so submit to ITU. **NOTE:** the aplication runs only under Windows.
* [GIMS](https://www.itu.int/en/ITU-R/software/pages/gims.aspx): used to file images.

# Preparing the MDB file
1. Start Space Caps, the application looks like the following screenshot.

[[Images/preparing_api/initialpage.png|Space Caps initial screen]]

2. Select the **API** tab and click on **New Notice**

[[Images/preparing_api/newapi.png|New API]]

3. The following screen will show up:

[[Images/preparing_api/api1stscreen.png|API 1st screen]]

The important fields to consider are:
  * **Date**: this is the date of creation (the current day is usually fine)
  * **A1f1.Notifying administration**: this is the code of the national administration (your country) used to file this application to ITU
  * **Administration Serial Nbr**: this is an _optional _field identifying your application. Leave blank if unknown.
  * **Geostationary / Non Geostationary Satellite network**: this specifies the type of satellite network in the filing. Typically this is a Non Geostationary network.
  * **Notice intended for**: this specifies what is the purpose for this API. Usually this is a new appliction (_Add_) but you can also modify (_Mod_) or suppress (_Sup_) an existing API. In the latter two cases, you have to insert the API number in the fiels **BR Identification No. of the Satellite Network to be Modified**.

4. If you selected to add a new satellite network, a window like the following one will show:

[[Images/preparing_api/newnetwork.png|New Network]]

The important fields to consider are:
  * **A1a. Identity of the network**: here you should type the name of the new satellite. Type a new value and do not click on the dropdown button as the network is new and not already in the database). In case you are modifying an existing network, you can select the name from the dropdown menu.
  * **A1g. Short Duration Mission**: this does not apply to amateur satellites but for further details please check [here](https://www.iafastro.org/assets/files/static/committees/am-wrc-19-outcome-iaf-20.pdf).
  * **A4b1. Number of Orbital planes**: nomber of orbital planes for the constellation being filed. In case the filing is for a single satellite, select 1.
  * **A4b2. Reference body**: body around which the satellite is orbiting. Normally this would be _Earth_.
  * **A4b1a. Constellation**: tick the checkbox in case you are filing for a constellation. Do not do it for a single satellite.
  * **A4b3a. Nbr of Satellites to NH**: maximum number of satellites simultaneously transmitting in the Northern emisphere. Set to 1 in case you are filing for a single satellite. 
  * **A4b3b. Nbr of Satellites to SH**: maximum number of satellites simultaneously transmitting in the Southern emisphere. Set to 1 in case you are filing for a single satellite. 

5. After you selected Earth as the orbiting body, the following one will show:

[[Images/preparing_api/newnetwork1.png|New Network orbit]]

The important fields to consider are:
  * **Orbital Plane id**: identifier for the orbits. Start from 1 and increment per each orbit added.
  * **4a. Inclin Angle**: orbital plane inclination with 1 single decimal digit.
  * **4b. Satellites in the plane**: number of satellites used per orbital plane. Set to 1 if you are filing for a single satellite.
  * **4c. Period ddd**: orbital period in days (max 3 digits). For LEO set to 0.
  * **4c. Period hh**: orbital period in hours (max 2 digits). Considering an orbit with a 98 minutes period, set the field to 1.
  * **4c. Period mm**: orbital period in minutes (max 2 digits). Considering an orbit with a 98 minute meriod, set the field to 38.
  * **4d. Apogee**: orbit apogee in kilometers. The number is expressed in engineering notation with the power of 10 set in field **4d. apog exp**. For a 780 km apogee, set the field to 780.
  * **4d. Apog exp**: orbit apogee exponent, expressing the power of 10 of the apogee. For a 780 km apogee set the field to 0.
  * **4e. Perigee**: orbit perigee in kilometers. The number is expressed in engineering notation with the power of 10 set in field **4d. perig exp**. For a 599 km perigee, set the field to 599.
  * **4d. perig exp**: orbit perigee exponent, expressing the power of 10 of the perigee. For a 599 km perigee set the field to 0.
  * **4f. Minimum Altitude**: minimum altitud for which the satellite can still be considered operational. This is a consideration from the satellite operator: 100 km (example) can be used to show that the satellite can be considered operational till de-orbiting. The number is expressed in engineering notation with the power of 10 set in field **4f. Min Alt exp**. For a 100 km altitude, set the field to 100.
  * **4f. Min Alt exp**: minimum altitude exponent, expressing the power of 10 of the perigee. For a 100km minimum altitude set the field to 0.

6. After all the fields have been selected, scroll the orbital information tab to the right, the following one will show:

[[Images/preparing_api/newnetwork2.png|New Network orbit]]

The important fields to consider are:
  * **4m. space station uses sun-synchronous orbit**: select _yes_ or _no_ depending on the dsired orbit.
  * **4n. local time reference**: select _A_ in case the orbit has an LTAN or _D_ in case of LTDN. This field is compulsory of _yes_ in answered in field **4m** otherwise it can be ignored.
  * **4o. local time HH:mm:ss**: local time of the ascending / descending node. This field is compulsory of _yes_ in answered in field **4n** otherwise it can be ignored.

7. Now click on the Beam button at the top, this will allow to add communication channels to the filing. A Beam is a communication chanel (uplink or downlink) specific to a certain satellite application. Certain satellites employ different channels on different bands (telemetry downlink in UHF and payload downlink in X-band) but also might have multiple channels in the same band (primary TT&C uplink and secondary TT&C uplink and transponder uplink). Separate every service into a separate channel to simplify the process. The following one will show:

[[Images/preparing_api/beam1.png|New beam]]

The important fields to consider are:
  * **B2. Beam type**: select if the current communciation channel is used for transmission or reception.
  * **B1a. Beam Designation**: this is a user-friendly beam name (_uplink_ or _downlink_ as an example).
  * **B3a1. Maximum Isotropic Gain**: the maximum antenna gain for this beam specified in dBi.
  * **B3c1 Co-planar Radiation pattern id**: here a "standard" antenna pattern can be selected. Clicking on the botton allows to open a window listing standard patterns. In case of an omni-directional antenna, please select pattern id _609_ or _610_ (no difference between them). If the antenna used has a specific pattern (patch or high-gain antenna, for example), select field **B3c1. Pattern in the form of equations/diag. See Attach no**. 
  * **B3c1. Pattern in the form of equations/diag. See Attach no**: this field allows to insert an annex number (incremental number identifying all anexes to this filing). A window will open to specify the attachment type and name.

8. Now click on the **B4a. Orbital link**: the following window will show:

[[Images/preparing_api/beam2.png|Orbital link]]

  * Ensure the checkbox **The current beam operates with all satellites in all orbits** is checked if this is appropriate for your configuration. For a filing for a single spacecraft, this is the case.
  * Clock Close and go back to the previous page.

9. Now click on the Group button at the top of the page. This page is used to further configure each beam present in the filing. The following window will show:

[[Images/preparing_api/group1.png|Beam group]]

The important fields to consider are:
  * **C4a. Cls Stn**: Select _EA Earth Station in the Amateur Service_ as this satellite operates in the amateurs service. It is important to ensure this value matches with the service on the ground network associated to this transmission.
  * **C4b. Nat Serv**:  Select _CP Station Open to Public Correspondance** as every service in the amateur service has to be public and usable by any amateur radio operator. The channel being described here is meant for telemetry downlink and, as such, it has to be public. The same applies to all other public services (like a transponder uplink or downlink) but it would not apply to the TT&C uplink since that one has to be private (select _CV Station open exclusively for correspondance of a private agency_).
  * C6. **Polarisation**: select the antenna polarisation used by the beam. _Linear_ polarisation is the most common case. The selection of linear polarisation requires also the selection of a polarisation angle. Considering satellites with limited attitude control, any value would be OK (like 0). _CR Circular Direct Polarisation_ refers to a right-handed polarisation while _CL Circular Indirect Polarisation_ refers to left-handed polarisation. _M Mized Polarisation_ refers to an antenna having a mixed polarisation in the operational beam, such as an omni-directional antenna doing circular polarisation (having thus linear polarisation in certain directions due to the limited axial ratio).
  * **C8f1. Space Station E.I.R.P.**: this fiels should contain the EIRP calculated as the maximum antenna gain plus the maximum output power in dBW.
  * **C11a. Service Area**: this field encodes the area in which this beam would be active. Clicking on the magnifier button allows to select one (or more) areas where the service would be active. FOr services active all over the world (like typical amateur satellites) select _XAA Shared throughout the world_.

10. Now click on the General Characteristics button, the following window will show:

[[Images/preparing_api/group2.png|Beam general characteristics]]

The important fields to consider are:
  * **A2b. Period of validity**: this field specifies for how many years this filing will be valid (from the date of its publication). If the satellite has a short lifetime, a short period of validity will make sure, with no effort, that the filing is suppressed after the satellite stop operating. Launch delays could, for example lead to a longer period of validity. The maximum is 7 years.
  * **A3a. Operating Administration or Agency**: this field identifies which institution (under the notifying administration, so it is country-specific) is going to operate the satellite.
  * **A3b. Responsible Administration**: this is the administration / agency under which the operating administration or agency is operating. This field depends on the notifying administration, so it is country specific).
  * Selct to which bean or goup of beams this settings apply to: they might be specific to one (or more) beam(s) or be applicable fo rthe whole filing. If they are applicable for the whole filing, specify _Apply to all groups in this notice_.

10. Click on the Emissions button, the following window will show:

[[Images/preparing_api/emissions1.png|Emission panel]]

The important fields to consider are:
  * **C7a. Designation of Emissions**: this is the [emissions designator](https://www.itu.int/en/ITU-R/terrestrial/workshops/wrs12/Miscellaneous/Appendix1.pdf). The first 4 fields are compulsory while the last two are optional.
  * **C8a1/C8b1. Maximum Peak Power**: maximum peak power used for this beam. This is just the emitted power, not the EIRP.
  * **C8a2/C8b2. Maximum Power Density**: maximum power divided by the necessry bandwidth (not the channel bandwidth) in dB

[[Images/preparing_api/Carrier1.png|Carrierpanel]]

[[Images/preparing_api/frequencies1.png|Frequency panel]]

[[Images/preparing_api/attachment1.png|Attachmentpanel]]

[[Images/preparing_api/EarthStation1.png|Earth Station panel]]

Under the _Edit_ menu, select _New Assoc Earth Station_ to create a new Earth station.

[[Images/preparing_api/EarthStation2.png|Earth Station panel]]

# Uploading graphical information with GIMS

> The below guide is adapted from [this presentation by Xiuqi Wang](https://www.itu.int/en/ITU-R/space/Documents/API_how%20to%20capture%20diagrams%20in%20GIMs.pdf). See also the ITU [GIMS tutorial](https://www.itu.int/en/ITU-R/software/Pages/gims_tutorial.aspx) and the [guide on capturing and validating diagram and attachment numbers for non-GSO networks](https://www.itu.int/en/ITU-R/space/Documents/NGSO%20guide%20for%20diagrams%20and%20attachments.pdf).

Under the current rules, all graphical information (antenna radiation patterns, service areas, etc.) has to be submitted in a GIMS database (.mdb), separate from the SpaceCap .mdb. For API filings, diagrams can be submitted as images, but they must be stored in a GIMS database with the correct diagram key (header), so that ITU can link each diagram to the right notice and beam.

> **Note:** an image is the quickest option, but GIMS warns that diagrams submitted as images are not taken into account by the BR examination software, and ITU strongly encourages submitting a digitized antenna pattern instead. For a simple amateur API an image is accepted.

Before you start, have the SpaceCap notice open next to GIMS and write down the values you will need for the diagram key: the **Notice ID**, the **notifying administration** (A1f1), the **satellite name** (A1a), and, for every beam that needs a diagram, the **beam designation** (B1a) and whether it is a transmitting or receiving beam (B2).

0. Open GIMS (it is installed together with SpaceCap as part of the BR Space software package) and create a new database with **Database -> New**, following the wizard. 

1. Create a new document with **Diagram -> New** (CTRL+N). In the **New** window select **NGSO Picture** and click **OK**.

   [[Images/preparing_GIMS/1_newpic.png|GIMS new document: NGSO Picture]]

   In the **NGSO Diagram Type** window select:
   * **Space Station Radiation Pattern (B3c1)** for an antenna on the satellite, or
   * **Earth Station Radiation Pattern (C10d5a)** for a ground station antenna.

   [[Images/preparing_GIMS/2_diagram.png|GIMS NGSO diagram type]]

2. Prepare the image. Antenna patterns must be clear, of high resolution and free of unnecessary labels, text or markings. Ccrop to just the contents of the graph . The title, axis caption and diagram key are added by GIMS (which is the whole reason of doing this).

3. Import the image. Click the **Insert a picture from a file** button next to it and select your file.

   [[Images/preparing_GIMS/3_import.png|GIMS insert picture button]]

4. Save the diagram. GIMS asks for the diagram key:

   [[Images/preparing_GIMS/4_save.png|GIMS diagram key]]

   Every field must match the SpaceCap notice exactly, otherwise BRSIS will not find the diagram during cross-validation:

   | Field | Value |
   |---|---|
   | Notice ID | The notice ID from the SpaceCap Notice Explorer, without leading zeros (`000000001` -> `1`). Some values may get autofilled now. |
   | Notification Reason | `A (Advanced Publication)` for an API filing. |
   | Administration | The notifying administration code from A1f1. |
   | Satellite Name | Exactly the network name from A1a. |
   | Beam Name | Exactly the beam designation from B1a, character for character. |
   | Emission / Reception | `E` (Emission = Downlink), `R` (Reception = Uplink). Must match B2 in SpaceCap.  |
   | Sequence Number | `1` for the first diagram of this type for this beam; increment if more are needed. |
   | Diagram Type | Pre-filled from step 1: `Space Station Radiation Pattern (B3c1)` or `Earth Station Radiation Pattern (C10d5a)`. |
   | Comment | Optional free text. |

   Click **Save & Close**. Repeat steps 1–4 for every beam (and associated earth station) that needs a pattern.

5. Quickly validate with the GIMS Database Explorer. Open it with CTRL+O and expand the notice. Check that every beam has the expected diagrams under it: beams marked with a red up arrow are Reception (uplink) beams, beams marked with a blue down arrow are Emission (downlink) beams.

   [[Images/preparing_GIMS/5_explore.png|GIMS Database Explorer]]

   Selecting a diagram in the explorer shows its full key at the bottom of the window:

   [[Images/preparing_GIMS/6_coding.png|GIMS diagram key coding]]

   For example, `000000002;A;DAVINCI   ;HOL;TC1   ;R;SSPAT;0;1` reads as:

   | # | Field | Example | Meaning |
   |---|---|---|---|
   | 1 | Notice ID | `000000002` | SpaceCap notice ID |
   | 2 | Reason | `A` | A = Advance publication |
   | 3 | Satellite name | `DAVINCI` | A1a, padded with spaces |
   | 4 | Administration | `HOL` | A1f1 |
   | 5 | Beam name | `TC1` | B1a, padded with spaces |
   | 6 | Emission / Reception flag | `R` | E = emission (downlink), R = reception (uplink) |
   | 7 | Diagram type | `SSPAT` | SSPAT = Space Station Radiation Pattern, ESPAT = Earth Station Radiation Pattern |
   | 8 | Diagram number | `0` | |
   | 9 | Sequence number | `1` | Sequence number entered when saving |

   Compare each line against the SpaceCap notice before moving on to validation.


# Validation with BRSIS

BRSIS-Validation checks the notice against the rules and, when you give it the GIMS database, also checks that every required diagram is present.

1. In SpaceCap, open the notice in the Notice Explorer and click **Validation**:
   1. select the **API** tab;
   2. click **Notice Explorer** in the left panel;
   3. select the notice in the **List of notices**;
   4. click **Validation** in the Control Box on the right.

   [[Images/brsys/1_validate.png|SpaceCap Notice Explorer validation]]

2. This opens a separate application, BRSIS-Validation (should have also been installed with SpaceCap):

   [[Images/brsys/2_runb.png|BRSIS validation window]]

   1. Check that the right notice was opened.
   2. If diagrams were captured in GIMS, click **Browse** under **Graphical data cross validation** and select the GIMS database (.mdb) created in the previous section.
   3. Click **Validate notice** and wait for the validation to finish.

3. Review the results. The result table lists every problem found:

   [[Images/brsys/3_result.png|BRSIS validation results]]

   * The header shows the number of **Fatal Errors** and **Warnings**. The **F/W** column marks each line: **F** (fatal) must be fixed before submission.
   * **Beam**, **E/R** and **Grp Id** show which beam and group the problem belongs to. Lines with these columns empty refer to the notice as a whole (e.g. orbit data).

   The result can also be exported in different formats for sharing using the **Export** button.
   Fix the errors in SpaceCap, then re-run validation. Repeat until there are no fatal errors left.