# DexterLab Release Notes — Version 1.3.0

Release Date: 2026-12-12
Status: Stable

DexterLab 1.3.0 introduces major protocol-compliance improvements across the parser ecosystem together with a new AXI-FULL to AHB-FULL bridge.

This release focuses on architectural correctness, protocol validation, improved maintainability, and complete alignment across all supported bus converters.

---

# 1. Overview

DexterLab provides a hardware-agnostic command parser capable of generating high-level transactions including:

- SINGLE accesses
- BURST accesses
- WRAP accesses
- FIFO operations
- Atomic command sequences
- POLL operations
- WAIT operations
- DUMP operations
- CHECK operations

Commands are expressed using simple `.cmd` files and executed through the unified parser interface:

```vhdl
t_cmd_out
t_rsp_in
```

The same parser interface is used across all supported bus protocols.

---

# 2. What's New in Version 1.3.0

### ✔ AXI Region Support

AXI-Full now provides complete support for:

- AWREGION
- ARREGION

Region information can now be propagated through the complete transaction path and verified during simulation.

This closes one of the remaining AXI-Full protocol compliance gaps identified during bridge development.

---

### ✔ New AXI-FULL to AHB-FULL Bridge

Version 1.3.0 introduces the first public release of the AXI-FULL to AHB-FULL bridge.

Features include:

- AXI-FULL write transactions
- AXI-FULL read transactions
- Single-beat transfers
- Multi-beat transfers
- Burst translation
- Timeout handling
- Error propagation
- Protocol validation
- Simulation support
- Complete documentation

The bridge serves as the foundation for future heterogeneous bus interoperability inside the DexterLab ecosystem.

---

### ✔ AHB Pipeline Compliance Update

AHB-Full and AHB-Lite converters were redesigned to correctly model the separation between:

```text
Address Phase
Data Phase
```

The previous implementation used a simplified internal model.

Version 1.3.0 introduces:

- Dedicated address-phase tracking
- Dedicated data-phase tracking
- Proper pipeline handling
- Beat-level transaction tracking
- Improved waveform visibility
- Improved protocol compliance

---

### ✔ Refactored AHB Architecture

AHB-Full and AHB-Lite converters now use dedicated internal processes:

```text
cmd_latch_proc
addr_phase_proc
data_phase_proc
rd_capture_proc
```

Benefits include:

- Improved readability
- Improved maintainability
- Easier debugging
- Cleaner ownership of internal signals
- Reduced architectural ambiguity

---

### ✔ Improved Error Reporting

Error reporting was enhanced across the ecosystem.

Improvements include:

- Beat-level error identification
- Accurate failing address reporting
- Improved timeout diagnostics
- Improved burst diagnostics

Reported information now consistently includes:

- Error code
- Error address
- Error beat index
- Transaction identifier

---

### ✔ Improved Burst Validation

Burst validation logic was revised and aligned across all backends.

Supported wrapping bursts remain:

- WRAP4
- WRAP8
- WRAP16

Unsupported wrapping bursts now generate explicit validation errors.

Examples:

```text
WRAP2
WRAP32
WRAP64
WRAP128
WRAP256
```

Result:

```text
BURST_ERR
```

This behavior avoids ambiguous protocol execution and provides deterministic diagnostics.

---

### ✔ AHB-Lite Simplification

AHB-Lite now uses a cleaner implementation based on the updated AHB-Full architecture.

The AHB-Lite slave model was simplified by removing fixed-length burst prediction and automatic address generation.

Benefits include:

- Simpler implementation
- Easier maintenance
- Better alignment with parser-generated addresses
- Consistent behavior across all transfer types

---

# 3. Included Components

### Parser Core

- Command parser
- Command scheduler
- Command validation
- Response generation
- Error handling framework

### Bus Converters

- AXI-Full
- AXI-Lite
- AHB-Full
- AHB-Lite

### Bus Bridge

- AXI-FULL to AHB-FULL Bridge

### Reference Slaves

- RAM model
- FIFO model
- Error-injection model

### Verification Environment

- GHDL support
- Vivado / XSIM support
- Regression command suites
- Automated validation scripts

---

# 4. Regression Validation

Version 1.3.0 has been validated using complete regression coverage.

Validated areas include:

- Parser functionality
- Base transactions
- FIFO transfers
- Burst transfers
- Wrap transfers
- Fill operations
- Poll operations
- Dump operations
- AXI converters
- AHB converters
- AXI region support
- Bridge functionality
- Timeout handling
- Error injection

Reference result:

```text
TOTAL EXEC ERRORS = 0
TOTAL ERRORS      = 0
SIMULATION RESULT = OK
```

---

# 5. Supported Protocols

Current supported bus protocols:

- AXI-Full
- AXI-Lite
- AHB-Full
- AHB-Lite

Additional supported infrastructure:

- AXI-FULL → AHB-FULL Bridge

All protocols continue to share the same parser interface and command format.

---

# 6. Recommended Usage

### HDL Integration

Use the parser through the unified command interface:

```vhdl
t_cmd_out
t_rsp_in
```

and connect the desired converter or bridge.

---

### Simulation

Recommended workflow:

1. Validate commands with GHDL
2. Validate waveforms with Vivado / XSIM
3. Run complete regression suites before release

---

### Command Development

Use:

- DRY_RUN
- CHECK
- POLL
- DUMP

to validate command files before full execution.

---

# 7. Known Limitations

Current limitations include:

- TileLink backend not yet implemented
- No vendor-specific scripts for:
  - Cadence Xcelium
  - Synopsys VCS
  - Mentor QuestaSim
  - Aldec Riviera-PRO
- No GUI front-end tools

These items remain candidates for future releases.

---

# 8. Summary

DexterLab 1.3.0 delivers:

- Stable parser architecture
- AXI Region support
- AXI-Full support
- AXI-Lite support
- AHB-Full protocol-compliant pipeline
- AHB-Lite protocol-compliant pipeline
- AXI-FULL → AHB-FULL Bridge
- Improved error reporting
- Improved timeout handling
- Improved burst validation
- Unified architecture across converters
- Complete documentation
- Automated regression environments
- Fully validated release

This release represents a major architectural refinement of the DexterLab ecosystem and establishes the baseline for future bridge, protocol, and reusable IP developments.

---

# End of Document
