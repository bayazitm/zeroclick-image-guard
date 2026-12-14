# ZeroClick Image Guard

A research project focused on identifying suspicious characteristics in image files and providing controlled file management through Android and Windows applications.

The project explores how machine learning and file structure checks can work together to assess image-related risks associated with zero-click attack scenarios.

## Project Status

Early research and development.

The project scope and methodology have been defined. Application development, model comparison, and integration are planned. Features described below represent the intended system.

## Overview

Image files may contain embedded scripts, malformed sections, or other suspicious characteristics. Some attacks exploit vulnerabilities in image-processing components when files are processed automatically.

ZeroClick Image Guard will examine selected image files and present understandable findings. The system will distinguish between model predictions, file structure warnings, and the outcome of protective actions.

## Planned Features

- Machine learning analysis of PNG images for signs of embedded scripts.
- File format and structure checks for PNG, JPEG, and WebP files.
- Detection of inconsistencies between file extensions and actual formats.
- Checks for malformed sections, invalid lengths, and incomplete file structures.
- Separate evaluation of WebP reference samples associated with a known image-processing vulnerability.
- Clear analysis results showing which checks were performed and what was found.
- Analysis history and file operation records.
- Quarantine, restoration, and user-confirmed deletion.
- Local analysis on Android and Windows.

## Research Goals

The project will investigate whether adding file structure checks to machine learning predictions helps identify suspicious files while maintaining an acceptable false alarm rate.

The evaluation will consider:

- Classification accuracy.
- Precision, recall, and F1 score.
- False positive rate.
- The contribution of additional file checks.
- Performance across image resolutions and file groups.
- Consistency between Android and Windows.
- Analysis time and memory usage.
- Reliability of quarantine, restoration, and deletion operations.

## Planned Approach

### 1. Feature Extraction and Model Training

Numerical features will be extracted from image files to examine characteristics that may indicate embedded scripts.

The following methods will be compared using the same training, validation, and test groups:

- Random Forest
- LightGBM
- Extra Trees
- Logistic Regression
- Support Vector Machine

Model selection will consider detection performance, false alarms, execution speed, and suitability for local mobile use.

### 2. File Structure Analysis

Format-specific checks will examine file signatures, internal sections, boundaries, and length information.

A structural warning will be reported separately from the model prediction. A malformed file will not automatically be classified as malicious.

### 3. Android and Windows Applications

The applications will provide file selection, analysis results, history, and controlled file operations.

Planned technologies include:

| Component | Technology |
| --- | --- |
| Model training and evaluation | Python, scikit-learn, LightGBM |
| Windows application | Python, PySide6 |
| Android application | Kotlin |
| Local model execution on Android | ONNX Runtime |

### 4. Integration and Testing

The trained model, file checks, and application workflows will be integrated and tested together.

Testing will cover supported formats, different resolutions, permission restrictions, interrupted operations, and consistent results across platforms.

## Analysis Workflow

1. Select an image file.
2. Check access permissions and identify the actual file format.
3. Run the applicable model and file structure checks.
4. Display findings and indicate whether analysis completed successfully.
5. Offer supported actions for suspicious files.
6. Record the analysis and file operation results.

## Quarantine and File Management

Suspicious files will be managed in an application-controlled quarantine area.

- File contents will not be previewed automatically during analysis.
- Restoration and permanent deletion will require separate user confirmation.
- Failed or incomplete operations will be reported clearly.
- If the original file cannot be moved or deleted, the application will indicate that it remains in its original location.

## Scope

ZeroClick Image Guard is an experimental research prototype.

Detecting an embedded script does not prove that a file can trigger a zero-click exploit. Likewise, a file passing structure checks does not guarantee that it is safe.

The application will operate within the permissions provided by Android and Windows. It will not have unrestricted access to other applications’ private storage or guarantee interception before another application processes a file.

Risk indicators will describe analysis findings, not the probability of a successful attack.

## Author

Mustafa Emin Bayazıt
