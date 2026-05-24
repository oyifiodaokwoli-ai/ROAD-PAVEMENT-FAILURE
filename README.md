# Road Pavement Failure Investigation Using Electrical Resistivity Tomography

## Project Overview

This repository contains a geophysical data processing workflow for investigating subsurface conditions associated with road pavement failure. The project applies Electrical Resistivity Tomography (ERT) principles to field survey data and generates professional resistivity pseudosections and inverse model visualizations for engineering and geotechnical interpretation.

The workflow is designed to support the identification of subsurface anomalies that may contribute to pavement distress, including weak zones, moisture accumulation, fractured materials, weathered layers, and competent resistive bodies. The analysis is implemented in Jupyter notebooks using Python-based scientific computing tools and is supported by exported figures and RES2DINV-style output graphics.

## Study Focus

The project examines electrical resistivity survey profiles along selected road sections in North-Central Nigeria. The notebooks process raw resistivity survey measurements, construct geoelectrical coordinate grids, interpolate apparent resistivity values, and generate three-panel resistivity sections commonly used in professional ERT reporting.

The primary outputs include:

- Measured apparent resistivity pseudosections
- Calculated apparent resistivity pseudosections
- Inverse model resistivity sections
- RES2DINV-style profile graphics
- Supporting visual plots for profile-based interpretation

## Methodological Framework

Electrical Resistivity Tomography is a non-destructive geophysical method used to estimate the spatial distribution of subsurface electrical resistivity. Variations in resistivity can indicate changes in lithology, water content, porosity, compaction, weathering, voids, and structural discontinuities.

This project uses field resistivity data and computational modelling steps that include:

1. Raw survey data ingestion from Excel format
2. Numeric cleaning and extraction of profile distance, electrode spacing, and apparent resistivity values
3. Pseudo-depth and estimated true-depth transformation
4. Cubic interpolation of irregularly spaced field data
5. Geometric masking to reproduce the triangular shape of ERT pseudosections
6. Gaussian smoothing to simulate calculated apparent resistivity response
7. Inverse model section generation for subsurface interpretation
8. Export of publication-ready profile figures

## Repository Contents

| File | Description |
| --- | --- |
| `Electrical Resistivity Survey Data .xlsx` | Raw electrical resistivity survey dataset used for profile processing. |
| `Electrical_Resistivity_Survey_PROFILE 1 .ipynb` | Jupyter notebook for one survey profile, including data preparation, interpolation, pseudosection generation, and inverse model visualization. |
| `Resistivity_Processing_Notebook PROFILE 2 .ipynb` | Jupyter notebook for the second survey profile, including ERT imaging, forward-style modelling, and RES2DINV-style output replication. |
| `PROFILE1 fig A.png` | Exported measured apparent resistivity figure for Profile 1. |
| `PROFILE 1 fig (b).png` | Exported calculated apparent resistivity figure for Profile 1. |
| `PROFILE1 fig (c).png` | Exported inverse model resistivity figure for Profile 1. |
| `PROFILE 2 fig1.png` | Exported figure for Profile 2. |
| `PROFILE 2 fig2.png` | Exported figure for Profile 2. |
| `PROFILE 2 fig3.png` | Exported figure for Profile 2. |
| `standard 3D Panel RES2DINV Output Graphic profile1 .jpg` | RES2DINV-style three-panel output graphic for Profile 1. |
| `standard 3D Panel RES2DINV Output Graphic profile 2 .jpg` | RES2DINV-style three-panel output graphic for Profile 2. |

## Technical Requirements

The project is intended to run in a Python environment with Jupyter Notebook support.

Recommended packages:

- Python 3.9 or later
- Jupyter Notebook or JupyterLab
- pandas
- numpy
- matplotlib
- scipy
- openpyxl

Install the required packages with:

```bash
pip install notebook pandas numpy matplotlib scipy openpyxl
```

## How to Run the Project

1. Clone or download this repository.
2. Open the project folder in Jupyter Notebook or JupyterLab.
3. Confirm that the Excel dataset is available in the repository directory.
4. Open either notebook:
   - `Electrical_Resistivity_Survey_PROFILE 1 .ipynb`
   - `Resistivity_Processing_Notebook PROFILE 2 .ipynb`
5. Update the notebook `file_path` variable if your local dataset path is different.
6. Run the notebook cells sequentially.
7. Review the generated pseudosections, inverse model sections, and exported image files.

## Expected Outputs

Running the notebooks produces visual outputs suitable for technical reporting and geophysical interpretation. These include:

- Field-data pseudosections showing measured apparent resistivity distribution
- Smoothed calculated apparent resistivity sections
- Inverse model sections showing estimated true-depth resistivity structures
- Color-contoured resistivity maps with profile distance and depth axes
- Exported image files for documentation, presentation, and report preparation

## Interpretation Value

The generated resistivity sections can support engineering decisions by helping identify subsurface conditions that may be associated with road pavement failure. Low-resistivity zones may indicate moisture-rich, clayey, fractured, or weakened materials, while high-resistivity zones may suggest competent bedrock, lateritic materials, boulders, or relatively dry compacted zones.

These interpretations should be integrated with geological knowledge, site observations, borehole data, pavement condition assessment, and other geotechnical investigations where available.

## Project Applications

This repository is suitable for:

- Road pavement failure investigation
- Geotechnical site characterization
- Engineering geophysics coursework or research
- ERT data visualization and reporting
- RES2DINV-style profile replication using Python
- Subsurface anomaly mapping for infrastructure assessment

## Limitations

The notebooks provide computational visualization and modelling support for ERT data interpretation. Final engineering conclusions should not be based on resistivity data alone. Electrical resistivity results are non-unique and may be influenced by moisture content, lithology, clay content, pore fluid chemistry, electrode contact conditions, and survey geometry.

For formal engineering design or remediation decisions, the results should be validated with complementary geotechnical or geological evidence.

## Recommended Citation

If this repository is used for academic or technical work, cite it as:

```text
Road Pavement Failure Investigation Using Electrical Resistivity Tomography.
Python-based processing and visualization of electrical resistivity survey data for pavement failure assessment.
```

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## Author

Prepared as a professional geophysical data processing and visualization project for road pavement failure assessment using Electrical Resistivity Tomography.
