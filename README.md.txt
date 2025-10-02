# Unified Applicable Time (UAT) Cosmological Framework
ΛCDM (Planck)	67.36	147.09	2.449	0.000	No
ΛCDM (SH0ES)	73.00	147.09	87.085	-84.636	No
UAT Solution	73.00	142.9	2.455	+0.006	Yes
Optimal Parameters
k_early = 1.0739 (7.39% early universe density enhancement)

r_d = 142.9 Mpc (2.85% reduction from Planck)

Transition redshift: z > 300 (smooth transition to standard evolution)

📁 Project Structure
UAT_Framework/
│
├── 📊 Analysis_Notebooks/
│   ├── UAT_cosmology_framework.ipynb      # First study: H(z) validation
│   └── UAT_BAO_tension_resolution.ipynb   # Latest study: Hubble tension
│
├── 🔧 Source_Code/
│   ├── uat_model.py                       # Core UAT implementation
│   ├── cosmological_functions.py          # Utility functions
│   └── visualization_tools.py             # Plotting utilities
│
├── 📈 Results/
│   ├── UAT_realistic_analysis/            # Generated output structure
│   │   ├── analysis/                      # Configuration & summaries
│   │   ├── data/                          # Observational datasets
│   │   ├── figures/                       # Publication-quality plots
│   │   └── tables/                        # Detailed results
│   └── validation_reports/                # Statistical validation
│
└── 📚 Documentation/
    ├── check_uat_dependencies.py          # Environment verification
    ├── theoretical_background.pdf         # Mathematical foundations
    └── replication_guide.md               # Step-by-step instructions

Example Usage
# Initialize UAT model
from uat_model import UATModel
from cosmological_parameters import CosmologicalParameters

cosmo = CosmologicalParameters()
uat = UATModel(cosmo)

# Calculate UAT predictions
rd_uat = uat.calculate_rd(k_early=1.0739, H0=73.0)
predictions = [uat.calculate_DM_rd(z, 73.0, rd_uat) for z in [0.38, 0.51, 0.61]]

Development Setup
# Create virtual environment
python -m venu uat_env
source uat_env/bin/activate  # Linux/Mac
# OR
uat_env\Scripts\activate     # Windows

# Install development dependencies
pip install -r requirements_dev.txt

# Run tests
python -m pytest tests/

📜 Citation
@article{percudani2025uat,
  title={Unified Applicable Time Framework: Resolving the Hubble Tension},
  author={Percudani, Miguel Angel},
  journal={Preprint},
  year={2025},
  url={https://github.com/miguelpercu/UAT_vs_Lambda_resolviendo_tension_de_Hubble}
}
📞 Contact & Support
Author: Miguel Angel Percudani

Email: miguel_percudani@yahoo.com.ar