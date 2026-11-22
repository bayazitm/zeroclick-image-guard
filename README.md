# Image Risk Analyzer

A research project for mobile and desktop applications that analyze image files for embedded scripts and structural risk indicators related to zero-click threats.

## Project Overview

Image files contain more than their visible content. Their internal structure, metadata, and pixel values can carry information that is not apparent when viewing the image.

This project investigates how machine learning and file structure checks can be used together to identify suspicious characteristics in image files. The planned system will present its findings through Android and Windows applications and provide controlled file handling options.

The project is currently in the research and preparation stage. A trained model and functional security applications are not yet available.

## Research Question

Can combining machine learning with file structure checks improve the identification of suspicious images compared with using a machine learning model alone?

## Research Hypothesis

A combined approach will achieve a higher detection rate than a model-only approach at a comparable false positive rate.

## Connection to Zero-Click Threats

Zero-click attacks may exploit vulnerabilities in software that automatically processes incoming content, without requiring the user to open a file or click a link.

This project focuses on image-related risk indicators relevant to this broader threat area. Two separate research tracks are planned:

- Detecting characteristics of scripts embedded in images.
- Examining file structure findings in reference samples associated with a known image processing vulnerability.

An image containing an embedded script is not automatically a zero-click exploit. Embedded-script detection results will therefore be evaluated separately from vulnerability reference findings.

The application will report findings from the checks it performs. It will not present a risk score as the probability that a zero-click attack will occur.

## Research Objectives

- Create an inventory of the available image dataset.
- Identify unreadable, incomplete, and duplicate files.
- Verify dataset labels, file formats, and image dimensions.
- Prepare training, validation, and test sets while keeping related image variants together.
- Extract candidate features from file structure and pixel values.
- Compare machine learning models for embedded-script detection.
- Develop structural checks for supported image formats.
- Compare model-only, structure-only, and combined approaches.
- Investigate WebP reference samples associated with CVE-2023-4863.
- Develop Android and Windows application prototypes.
- Evaluate detection performance, processing time, and file handling behavior.

## Planned Analysis Components

### Dataset Preparation

The first development stage will focus on understanding the available data.

A dataset inspection tool is planned to record:

- Dataset source and class label
- File path and size
- File format
- Image dimensions
- Readability and validation results
- SHA-256 file hash
- Duplicate file relationships
- Source image relationships, where they can be established

The currently available dataset was recovered from an incomplete archive. Its usable contents must be verified before model training.

### Embedded-Script Detection

The initial classification experiment will use suitable samples from the Mavis dataset.

The task will distinguish clean images from images containing scripts embedded using the methods represented in that dataset.

Candidate features will be investigated using file properties and pixel statistics. Random Forest and LightGBM are planned as initial model candidates.

Results from this experiment will describe performance on the evaluated embedded-script detection task. They will not establish general zero-click attack detection capability.

### File Structure Checks

Structural analysis is planned for PNG, JPEG, and WebP files.

Candidate checks include:

- File extension and actual format consistency
- Header and section consistency
- Declared section lengths
- Unexpected trailing data
- Incomplete or unreadable file structures

An unusual structure will be treated as a finding that requires interpretation, rather than automatic proof of malicious content.

### Vulnerability Reference Study

A separate study will examine documented WebP reference samples associated with CVE-2023-4863.

The study will record sample provenance, expected characteristics, and the findings produced by the implemented checks.

These samples will not be treated as a large, representative zero-click training dataset. Their evaluation will remain separate from the Mavis classification experiment.

### Risk Reporting

The planned application will distinguish between:

- Model findings
- File structure findings
- Checks that were not applicable
- Checks that could not be completed

Each result will include an explanation of the checks performed and the findings observed. An incomplete analysis will not be reported as a clean result.

## Dataset Handling

The initial dataset source is the Mavis research project:

https://github.com/AndreasSchaffhauser/Mavis

Additional datasets may be considered after checking their availability, licensing, formats, and label compatibility.

Datasets will not be merged solely because they contain hidden information. A hidden-data label and a malicious-script label do not necessarily represent the same classification task.

Raw datasets, recovered archives, and potentially harmful samples will not be committed to this repository.

Embedded content will be inspected as data and will not be executed.

## Evaluation Plan

The following approaches will be compared using the same held-out test files:

1. Machine learning only
2. File structure checks only
3. A combined approach

Planned evaluation metrics include:

- Recall
- Precision
- False positive rate
- F1 score
- ROC-AUC
- Processing time

Related variants of the same source image will remain in the same dataset split to reduce data leakage.

Model selection and decision thresholds will be determined using training and validation data. The test set will be reserved for final evaluation.

No experimental performance results are available yet.

## Planned Applications

### Android

The Android application is planned to support:

- File selection through permitted system interfaces
- Analysis of files shared with the application
- Background tasks within platform permissions and execution limits
- Findings and analysis history
- Controlled quarantine and restore actions

The application will not assume unrestricted access to private files belonging to other applications.

### Windows

The Windows application is planned to support:

- Manual file selection
- Monitoring of user-selected folders
- An analysis queue
- Findings and analysis history
- Controlled quarantine and restore actions

Protective actions will apply to file operations that the application can control. Quarantining one copy will not be presented as neutralizing every copy of the file.

## Planned Technologies

The initial technology choices are:

| Component | Planned Technology |
|---|---|
| Dataset inspection and experiments | Python |
| Machine learning | scikit-learn and LightGBM |
| Android application | Kotlin |
| Windows application | Python and PySide6 |
| On-device model inference | ONNX Runtime, subject to compatibility testing |

Technology choices may be refined during early implementation and deployment experiments.

## Development Roadmap

- [ ] Set up the repository and development environment.
- [ ] Implement the dataset inspection tool.
- [ ] Verify file integrity, labels, and duplicate relationships.
- [ ] Prepare reproducible dataset splits.
- [ ] Implement feature extraction.
- [ ] Train and evaluate initial models.
- [ ] Implement file structure checks.
- [ ] Complete the WebP reference study.
- [ ] Compare the individual and combined approaches.
- [ ] Develop the Windows prototype.
- [ ] Develop the Android prototype.
- [ ] Test file handling and quarantine behavior.
- [ ] Document experimental results.

## Current Status

The project is in its initial research and preparation stage.

The proposal and preliminary interface designs have been prepared. Dataset validation, model training, and application implementation remain planned work.

Interface mockups and example scenarios do not represent completed security analyses or measured model results.

Installation and usage instructions will be added as executable components become available.

## Research References

- **Mavis — embedded PowerShell script detection**
  
  https://github.com/AndreasSchaffhauser/Mavis

- **Efficient Detection and Recovery of Malicious PowerShell Scripts Embedded into Digital Images**
  
  https://doi.org/10.1155/2022/4477317

- **MalJPEG: Machine Learning Based Solution for the Detection of Malicious JPEG Images**
  
  https://doi.org/10.1109/ACCESS.2020.2969022

- **FORCEDENTRY technical analysis**
  
  https://projectzero.google/2021/12/a-deep-dive-into-nso-zero-click.html

- **Blasting Past Webp**
  
  https://projectzero.google/2025/03/blasting-past-webp.html

## License

A license has not yet been selected for this repository.

Third-party datasets, tools, and research materials remain subject to their respective licenses and terms.
