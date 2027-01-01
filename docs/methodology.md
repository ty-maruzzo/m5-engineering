# Measurement rules

## Before testing

- Choose the task, the metric, its unit and what counts as usable before collecting data. Describe exactly when timing starts and ends.
- Record the setup ID, application version, input source, settings and measurement tool. Keep background activity and power mode consistent.
- For steady performance, do one unscored warm-up and aim for five measured attempts per condition. For cold starts, document how you reset the application between attempts. Record deviations.

## Keep the evidence

- Use one row per attempt. Give paired runs the same pair ID when comparing conditions. Record failures with a reason and leave unavailable measurements blank. A blank differs from zero.
- Preserve original readings. Put calculations in a separate summary sheet or CSV. Save new sessions under dated filenames and link them from the experiment README.
- Report successful attempts out of total attempts, median and range for each condition. Explain exclusions. Keep units on charts and tables.
- For simultaneous tasks, measure both over the same interval. Compare each against its own solo baseline. For throughput, percentage loss is 100 × (solo − concurrent) / solo. For elapsed time, percentage increase is 100 × (concurrent − solo) / solo. Use positive baselines.
- Identify the compute device only when measured. A selected acceleration option alone does not establish which processor ran the workload.

## Before publishing

Check screenshots, CSVs and logs for private prompts, local paths and identifying details. Link to external models, games and sample files and record versions. Only redistribute material you have permission to share.
