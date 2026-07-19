# Project: Galactic Archaeology and the Mystery of Omega Centauri

## Description

This repository contains an automated workflow for the kinematic identification and photometric analysis of the Omega Centauri cluster using data from the **Gaia DR3** mission.

## Project Structure
- `pipeline.sh`: Automates the entire workflow (the only script required to run to reproduce the results).
- `1_descarga_omega.sh`: Performs an ADQL query for Omega Centauri and extracts the columns that will be used for the analysis, saving them into a CSV file.
- `2_crear_db.py`: Uses Pandas to read the CSV file and clean the extracted data; it also uses sqlite3 to create the database.
- `3_analisis.py`: Connects to the database and generates the proper motion map of all the stars as well as the color-magnitude diagram of the cluster.
- `analisis_final.png`: The final generated image that includes the kinematic cleaning comparison.
 
## Data Used 
Photometric and proper motion data of nearly 165,000 stars were obtained via VizieR from the Gaia DR3 catalog. This data includes magnitudes in the G, BP, and RP bands, as well as the coordinates for each object and their proper motion values in right ascension (pmRA) and declination (pmDE).

The magnitudes in the BP and RP bands allow for the estimation of the color index, defined as (BP-RP), where BP corresponds to the blue band and RP to the red band of the spectrum. Stellar color is a direct indicator of surface temperature.

On the other hand, proper motion allows us to identify the approximate coordinates where the cluster is located on the plot. This helps narrow down the subsequent analysis and construct the color-magnitude diagram specifically for the cluster of interest. The coordinates for Omega Centauri in degrees found in SIMBAD are:
* **ra** = 201.6965
* **dec** = -47.4795

## Results

![Plots](analisis_final.png)

## Results Analysis and Physical Characterization

### Kinematic Identification 
The first fundamental step for this galactic archaeology analysis was the isolation of the stars belonging to the cluster. When plotting the proper motion (pmRA vs. pmDE), a clear over-density (the "swarm") was identified, distinguishing itself from the erratic movement of the Milky Way's field stars.

Because there were stars located very far from the origin, a strategic centering of the image was performed on the axes **x=(-10, 4)** and **y=(-12, 2)**. To extract only the members of Omega Centauri, spatial filters were applied on the proper motion plane with the following boundaries:
* **pmRA (x):** [-6, 0]
* **pmDE (y):** [-9, -4.5]

This cleaning process removed a large portion of the background noise, ensuring that the subsequent photometric analysis is truly representative of the studied cluster.

### Morphology of the Color-Magnitude Diagram (CMD)
Following the processing and filtering of the Gaia DR3 data, the resulting Hertzsprung-Russell diagram shows a well-defined structure of stellar evolutionary phases. Comparing the raw data (in red) with the filtered data (in blue) highlights the importance of this process:

* **Main Sequence (MS):** A high density of stars is observed at the bottom, extending up to the turn-off point near a G magnitude of 18.
* **Red Giant Branch (RGB):** The upward slope toward the red side is clearly visible, which is typical of old stellar populations. 
* **Horizontal Branch (HB):** A horizontal branch extending significantly toward the blue side (G magnitudes between 14 and 15) was identified. This structure is an indicator of its complex formation history and its potential origin as the core of a disrupted dwarf galaxy.

## Conclusions 
The success of the kinematic filtering is evident when observing how clean the main sequence becomes. The dispersion of points on the giant branch suggests that we are analyzing a system with multiple stellar populations, reinforcing the theory that Omega Centauri is not a simple globular cluster, but rather the archaeological remnant of a dwarf galaxy merger event with the Milky Way billions of years ago. 

In a normal globular cluster, all stars are born at the same time and from the same cloud, meaning the RGB should be very narrow. The fact that it is wide in Omega Centauri confirms the presence of multiple stellar populations with different metallicities. This proves that the object possessed enough mass to retain gas and form new generations of stars—a characteristic unique to galaxies.

It is remarkable to see how, starting from a sample of nearly 165,000 stars, the data can be reduced to a fraction that represents the cluster using kinematic filters. This demonstrates that the precision of proper motions in the **Gaia DR3** mission is high enough to separate objects thousands of light-years away using simple visual clustering, SQL queries, and Pandas.
