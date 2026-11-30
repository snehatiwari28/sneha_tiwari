Ridgeline Schools Weather Network


Student: Sneha Tiwari  
Project: Ridgeline Schools Weather Network  



Phase 1

I have been given a weather network dataset assignment called Ridgeline Schools Weather Network. I want to approach this properly instead of immediately writing code.

First, help me understand what the assignment is actually asking me to do. Go through the available dataset structure, documentation, station information, weather CSV files, GPS files and maintenance records.

I want to identify what each file contains, how the different files relate to each other, and what kind of data-quality problems I should be looking for.

Please explain things in a beginner-friendly way. Don't assume that every unusual weather reading is an error. Some stations may be located in completely different environments, so genuine weather variations need to be preserved.

Before suggesting any corrections, help me build a clear understanding of the dataset.

Prompt 1.2  Investigating individual stations

Now I want to investigate all eight weather stations individually.

Please examine their temperature, humidity, pressure, rainfall, wind speed, wind direction, solar radiation and timestamp patterns.

Look for things such as:
- Sudden changes or unrealistic readings.
- Sensors getting stuck at the same value.
- Missing observations and duplicate timestamps.
- Calibration changes after maintenance.
- Unusual patterns that might actually be caused by local weather conditions.
- Differences between neighbouring stations.

For every suspicious observation, explain why it looks unusual and what evidence supports that conclusion.

I don't want assumptions to be treated as facts. Separate confirmed problems, possible problems and genuine environmental variations.

Prompt 1.3 Cross-checking GPS and maintenance records

I also have GPS/NMEA files and a maintenance log. I want these to be used as supporting evidence rather than treating the weather CSV files independently.

Please compare GPS timestamps and coordinates against the station records. Check for invalid GPS sentences, checksum problems, missing fixes, station-coordinate mismatches and possible clock differences.

Also compare the maintenance dates with changes in the sensor readings. I want to know whether a sensor replacement, battery change, cleaning or other maintenance activity could explain an observed change.

Please show the evidence behind every important finding. In particular, don't automatically correct a sensor just because its readings differ from neighbouring stations.

Prompt 1.4 Building the investigation findings

Based on the complete investigation, prepare a consolidated list of findings for all stations.

For each issue, include:
- Station and affected channel.
- Approximate start and end time.
- Number of affected readings, where possible.
- What was observed.
- Supporting evidence.
- Confidence level.
- Whether the issue should be corrected, flagged, excluded or simply documented.

Please also identify observations that should deliberately remain unchanged because they are likely genuine weather conditions.

I want the investigation to be detailed enough that another person can understand why each decision was made.


Phase 2  Designing the Solution

Prompt 2.1 — Planning the architecture

Now that the investigation is complete, I want to design the Python solution before implementing it.

The solution should be modular and easy to understand. Please propose a proper folder structure and explain what each module should be responsible for.

I want separate modules for loading the data, GPS checks, timestamp checks, sensor checks, spatial checks, maintenance correlation, corrections, summaries, reports and the command-line interface.

Use Python's standard library wherever possible. Avoid unnecessary external dependencies.

The program should be reusable rather than written specifically for these eight stations.

Prompt 2.2  Defining the data-quality rules

Help me convert the investigation findings into clear and reusable data-quality rules.

I want to distinguish between:
- Invalid sensor observations.
- Structural corrections.
- Metadata corrections.
- Informational observations.

Please define how severity levels should work and how the system should record the reason for each flag.

One important requirement is that genuine extreme weather must not be incorrectly classified as bad data. For example, high wind or low temperatures at an alpine station should not automatically be considered sensor failures.

Also explain how maintenance records should influence the investigation without being treated as conclusive proof.

Prompt 2.3 Planning conservative corrections

Before implementation, I want to finalise exactly which changes the system is allowed to make.

Please use the investigation evidence to establish a conservative correction policy.

The solution should only change data when there is strong supporting evidence. If an issue cannot be confidently corrected, it should be flagged and documented instead.

Make sure the original dataset remains untouched. All corrected outputs must be written to a separate output directory.

Also define how climate summaries should handle excluded observations so that invalid measurements do not distort the results.



Phase 3 Implementation

Phase 3.1 Project foundation and data loaders

I am ready to start implementing the project.

Let's begin with the basic Python project structure, configuration, data models and file loaders.

I want the program to discover the station data, read the weather CSV files, load station metadata, and access GPS and maintenance records.

Please keep the code readable and modular. Use meaningful function names, proper error handling and type hints where appropriate.

Create unit tests for the loaders and basic project functionality. Don't move ahead to advanced anomaly detection until the foundation is working correctly.

Phase 3.2 GPS and timestamp validation

Now let's implement the GPS and time-validation modules.

I want to check NMEA sentence checksums, GPS fix validity, coordinate information and timestamp consistency.

For weather timestamps, check:
- Missing time intervals.
- Duplicate timestamps.
- Irregular sampling.
- Clock shifts.
- Misaligned observations.

Use the GPS records as independent evidence when investigating clock problems.

In particular, if a station's logger clock has shifted, don't simply modify every timestamp. Identify the exact affected portion and make the correction only when the evidence supports it.

Preserve the original row information so that every structural change can be traced.

Please add unit tests for normal cases, edge cases and the known dataset issues.

Phase 3.3  Sensor-quality checks

Next, implement the sensor validation module.

I want separate checks for temperature, humidity, pressure, rainfall, wind and solar radiation.

Detect unrealistic values, stuck sensors, sudden jumps, suspicious plateaus and possible sensor degradation.

Please be careful with humidity readings above 100%, sentinel temperature values, solar-radiation patterns and unusual weather conditions.

Don't create rules that blindly remove every extreme observation.

I also want the system to distinguish between readings that are definitely invalid and readings that merely need investigation.

Add tests for the known problems as well as legitimate extreme and borderline observations.

Phase 3.4 Spatial and cross-station analysis

Now implement the spatial and cross-station checks.

Use neighbouring stations to identify possible calibration changes, unusual sensor behaviour and inconsistencies.

However, stations may have different elevations and local environmental conditions. Please account for that before comparing their measurements.

Investigate the known pressure, wind, rainfall and temperature issues using supporting station data and maintenance records.

I want the system to identify suspicious changes without automatically applying calibration corrections based on simple averages or ratios.

Make sure genuine local weather differences are not incorrectly flagged as faults.

Add tests for the identified anomalies and for cases where stations legitimately differ.
Phase 3.5  Corrections, summaries, reports and CLI

The individual validation modules are now in place. Let's connect everything into the complete processing pipeline.

I want the system to:
1. Load the original dataset.
2. Run all validation checks.
3. Consolidate and classify the findings.
4. Apply only approved structural and metadata corrections.
5. Preserve uncorrected sensor values unless a correction has strong evidence.
6. Generate station-wise climate summaries.
7. Produce a detailed quality report.
8. Produce a validation report.
9. Write all deliverables to the output directory.

Please also implement a command-line interface so I can run the complete pipeline with one command.

The output should be deterministic. Running the same input twice should produce identical results.

Add integration tests to verify the complete pipeline and make sure the original workspace is never modified.

Phase 4 Improving Submission Readiness

Prompt 4.1  Making the solution reusable

I want to check whether the program is genuinely reusable or whether it only works because the current dataset has exactly eight stations.

Please review the implementation for hardcoded station IDs, fixed assumptions about dataset dates, fixed row counts and other dataset-specific logic.

Make the station discovery and date-grid handling more flexible.

Test the program using a separate synthetic dataset with different station IDs and a different date range.

Do not break the existing dataset's results while making these changes.
Prompt 4.2  Improving automated tests

Please review the complete test suite.

I want the tests to cover the actual processing pipeline, known anomalies, edge cases, output schemas and correction safeguards.

Also make sure that the tests can run in two situations:
- When the original assignment workspace is available.
- When the original workspace is not available.

For the second situation, use synthetic test data rather than depending on the original assignment files.

Report the exact number of tests passed, failed, skipped and errored. Don't claim that tests passed unless they were actually executed.

Prompt 4.3 Preparing the final submission folder

Now help me prepare the submission deliverables.

I need a clean submission folder containing:
- A seven-column `flags.csv`.
- A climate summary CSV.
- A two-page network health report.
- A quality report.
- A validation report.
- A concise `DECISIONS.md`.

Keep the detailed internal audit output separate from the simplified submission flags file.

Make sure the seven-column file has exactly these columns:

`station_id,channel,issue,action,start_utc,end_utc,note`

Please verify the number of records, column order, formatting and consistency with the detailed audit output.

 Prompt 4.4  Writing the decision document

I need to prepare my final decision document for the assignment.

Please use the actual investigation findings and generated output files to explain the most important decisions.

I want to clearly explain:
- Which station I would prioritise for field inspection and why.
- Which finding I am least certain about.
- An example of an error or limitation in the automated analysis and how it was handled.
- How the solution could scale to a network with hundreds of stations.
- Any additional quantitative analysis requested by the assignment.

Keep the writing clear, concise and technically defensible. Do not invent evidence or claim certainty where the data does not support it.

Prompt 4.5  Final integrity and portability checks

Before submission, I want a thorough audit of the complete project.

Please verify:
- All automated tests pass.
- The CLI runs successfully.
- The output files are generated correctly.
- The submission flags file follows the exact seven-column schema.
- The original dataset has not been modified.
- Generated results remain deterministic.
- No private workspace files, absolute local paths or personal information are accidentally included in the deliverables.
- The project still works when the original workspace directory is unavailable, using the synthetic test suite.

Also compare the important output hashes against the previous verified baseline.

Please report actual results and clearly identify anything that still needs attention.

Phase 5 Final Repository and Documentation
Prompt 5.1  Preparing the GitHub repository

I now need to prepare the project for GitHub submission.

The repository should be named `sneha-tiwari`.

Please review the root folder and make sure it contains the source code, tests, README, decisions document and required submission files.

The original assignment dataset must not be uploaded.

Review the `.gitignore` file carefully and make sure that private workspace data, unnecessary generated files, temporary files and local environment files are excluded.

Also inspect the Git history and repository status. Do not fabricate old commits or backdate commits. I want the history to reflect genuine work.

 Prompt 5.2  Preparing the README

Please prepare a concise root README that explains the project and how to run it.

The first four lines must contain:
1. Full name.
2. Email address.
3. Video link.
4. One-command execution instruction.

The execution command should be:

`py -m checker.cli --input-dir workspace --output-dir output --write-outputs --validate`

Mention the Python requirement and that the project uses the standard library.

Keep the README straightforward and suitable for an assignment reviewer.

Prompt 5.3  Final reviewer-style audit

Act as an independent technical reviewer evaluating this assignment.

Don't assume the implementation is correct just because the development work is complete.

Inspect the project structure, code, decisions, reports, flags, tests and documentation.

Look for:
- Unsupported assumptions.
- Incorrect anomaly classification.
- Over-aggressive corrections.
- Missing evidence.
- Inconsistent counts between reports.
- Broken file references.
- Dataset leakage.
- Incomplete submission requirements.

Give me a clear final assessment, separating verified items from anything that still needs manual attention.

I want to submit a technically honest and reproducible solution rather than simply a project that appears complete.

