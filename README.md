### Hospital patient flow simulation
How long do patients wait in the emergency department for an inpatient bed? We built a Python discrete-event simulation of 356 beds across 12 wards to study how admission rules and discharge timing affect that wait.

Team: Daniel Biancolin and Eric Ornston · MIE360, University of Toronto

### What we found
The baseline simulation estimated a mean wait of 4.67 hours from bed request to admission. Allowing oncology patients to use an additional ward reduced the simulated average to 2.99 hours, but increased waits for orthopedic patients. Moving the daily discharge approval window one hour earlier saved only about 37 seconds per patient.

These are simulation estimates for a course case study, not observed changes in a hospital.

### How the model works
- We estimated hourly demand from 7,141 requests over 100 days and fitted treatment time distributions for five specialties.
- The SimPy model routes requests to eligible wards. Beds stay occupied through treatment, discharge approval and cleaning.
- We compared a change in ward eligibility with the baseline and separately evaluated 24 possible discharge windows.

### Running the notebook
The course datasets are not included in this repository. To reproduce the analysis, place authorized copies of Data_Arrivals.csv and Data_TreatmentTimes.csv in a local data/ folder at the repository root.
1. From the repository root, run uv sync to install the project dependencies.
2. Open [sim_code_MIE360.ipynb](sim_code_MIE360.ipynb) in a Jupyter-compatible editor and select the project environment as the Python kernel.
3. Run the cells in order. Review the warm-up plots before running the full simulation experiments.