# CIF Reader

A lightweight, dependency-free Python package for reading and standardizing Crystallographic Information Files (CIFs) from multiple major sources. It provides a unified interface to extract crystallographic data regardless of whether the file originates from ICSD, PCD, or ShelXL.

## ✨ Features

- **Automatic Format Detection**: `read_cif()` inspects the file content and automatically routes parsing to the appropriate format-specific reader.
- **Unified Data Structure**: All supported formats return objects with identical attributes (`id`, `formula`, `Z`, `space_group_number`, `cell`, `site_data`, etc.).
- **Crystallographic Parsing Utilities**:
  - Strips uncertainty values from numeric fields (e.g., `5.123(4)` → `5.123`)
  - Normalizes fractional coordinates to `[0.0, 1.0]`
  - Detects partial occupancies / structural defects
- **Robust Formula Parser**: Handles complex stoichiometry including parentheses, decimal coefficients, and metallofullerenes (adapted from `pymatgen`).
- **Verbose Mode**: Optional progress tracking for debugging or batch processing.

## 📦 Installation

The package uses only Python standard library modules (`abc`, `collections`, `re`, `os`). No third-party dependencies are required.

To install:
```bash
pip install -e .
```

Or use directly from source:
```python
import sys
sys.path.append("path/to/33_CRAFT/cif_reader")
from cif_reader import read_cif
```

## 🚀 Usage

### Quick Start (Auto-detection)
```python
from cif_reader import read_cif

# Automatically detects ICSD, PCD, or ShelXL format
reader = read_cif("my_structure.cif", verbose=True)

print(f"Database ID : {reader.id}")
print(f"Formula     : {reader.formula}")
print(f"Space Group : {reader.space_group_number}")
print(f"Cell Params : {reader.cell}")
print(f"Has Defects : {reader.has_defect()}")

# Access parsed atomic sites
for site in reader.site_data:
    print(site["label"], site["coordinates"], site["occupancy"])
```

### Direct Format Import (Optional)
If you know the source format, you can instantiate readers directly:
```python
from cif_reader import ICSD_reader, PCD_reader, SXL_reader

reader = ICSD_reader("icsd_87654.cif")
reader = PCD_reader("pcd_entry.cif")
reader = SXL_reader("refinement_res.cif")