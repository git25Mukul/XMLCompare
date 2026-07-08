# VMAS XML Comparison Tool

VMAS XML Comparison Tool is a Python-based utility for comparing two VMAS/XML configuration files and generating a human-readable comparison report. It supports both **GUI mode** using Tkinter and **CLI mode** for automation or scripting workflows.

The tool is designed to help users identify XML configuration differences, including structural and text-level changes, with optional support for Excel reporting.

## Features

- Compare two XML files side by side.
- Generate an HTML comparison report.
- Optional Excel report generation using `openpyxl`.
- GUI interface built with Tkinter.
- CLI mode for automation.
- Encoding-resilient XML file loading.
- Supports multiple encodings such as:
  - UTF-8
  - UTF-16
  - Latin-1
  - CP1252
- Uses `lxml` when available, with fallback to Python’s built-in `xml.etree.ElementTree`.
- Supports semantic comparison of embedded XML, SCXML, JSON, CDATA, and plain text.
- Inline HTML diff generation for changed text.
- XML canonicalization support for consistent comparisons.
- Background comparison worker thread for GUI responsiveness.
- Optional self-test mode.
- Windows DPI awareness support.

## Version
