# Continuous Intelligence

This site provides documentation for this project.
Use the navigation to explore module-specific materials.

## How-To Guide

Many instructions are common to all our projects.

See
[⭐ **Workflow: Apply Example**](https://denisecase.github.io/pro-analytics-02/workflow-b-apply-example-project/)
to get these projects running on your machine.

## Project Documentation Pages (docs/)

- **Home** - this documentation landing page
- **Project Instructions** - instructions specific to this module
- **Your Files** - how to copy the example and create your version
- **Glossary** - project terms and concepts

## Additional Resources

- [Suggested Datasets](https://denisecase.github.io/pro-analytics-02/reference/datasets/cintel/)

## Custom Project

### Dataset
The dataset used in this project includes system performance metrics collected over two periods: a reference period and a current period. The data contains fields such as requests, errors, and total latency in milliseconds. The reference dataset represents normal system behavior, while the current dataset represents recent system activity.

---

### Signals
The main signals used in this project include:
- Average number of requests
- Average number of errors
- Average latency (in milliseconds)
- Error rate (errors divided by requests)

New signals created:
- Error rate difference between current and reference data
- Drift flags for each metric
- Overall drift flag combining all conditions

---

### Experiments
I modified the original drift detection program by adding a new metric called **error rate**. I calculated the error rate for both reference and current datasets and then computed the difference between them.

I also added:
- A new threshold for error rate drift detection
- A new drift flag for error rate
- An overall drift flag that combines all drift indicators (requests, errors, latency, and error rate)

---

### Results
After running the modified program, new columns appeared in the output:
- error_rate
- error_rate_difference
- error_rate_is_drifting_flag
- overall_is_drifting_flag

The system successfully detected drift not only in raw metrics but also in error rate, providing a more detailed view of system performance changes.

---

### Interpretation
This modification improves the quality of analysis by focusing on **system reliability**, not just raw counts. The error rate helps identify whether the system is becoming less stable relative to the number of requests.

The overall drift flag simplifies decision-making by indicating if any critical metric is drifting. This approach can help analysts detect problems earlier and take action before system performance degrades significantly.
