# Sufian

I work on AI infrastructure at Google Cloud. I'm a research affiliate at [MIT CSAIL](https://www.csail.mit.edu/person/sufian-aldogom) and teach at [Stanford Continuing Studies](https://profiles.stanford.edu/sufian-aldogom) and MIT Beaver Works.

I like problems where two programs give different answers and both say they succeeded.

### Which reading changed?

[![Three parallel lines between buses 42 and 7. The second line's reading at bus 7 changes from −2.0 to +0.5 MVAr.](terminal.svg)](https://github.com/SufianTA/powergrid-validation#find-a-planted-reporting-error-in-under-a-minute)

I built [PowerGrid Validation](https://github.com/SufianTA/powergrid-validation) to trace disagreements back to the original grid model. In this example I changed one reading and shuffled the rows in the export. The voltages stayed the same. The check traces the error to bus 7 on the second of three parallel lines.

[Run the example with standard Python](https://github.com/SufianTA/powergrid-validation#find-a-planted-reporting-error-in-under-a-minute) · [Try the IEEE 300-bus case](https://github.com/SufianTA/powergrid-validation#reproduce-the-ieee-300-bus-comparison)

I keep [measurement notes](https://github.com/SufianTA/measurement-notes) on smaller surprises, including how a two-hour interval turned into 7.2 milliseconds and why the order of two NumPy calls mattered.

### Is −0.005° close enough to zero?

With a tolerance of 0.01°, I’d give it full credit. [An MITx grader](https://github.com/mitodl/mitx-grading-library/pull/377) put the answer 359.995° away. I keep [the failing example and the proposed fix](https://github.com/SufianTA/regression-runs#public-examples) side by side so you can check the difference.

### Selected contributions

- **[PowerMCP](https://github.com/Power-Agent/PowerMCP/pull/182)** — After two lines go out of service, how close is a third to its rating? My change reports the power at both ends and uses the larger reading to calculate the remaining margin.
- **[ToolUniverse](https://github.com/mims-harvard/ToolUniverse/pull/184)** — I added support for OpenAI-compatible endpoints so researchers can run the same agent tools against different model providers. I also coauthored the [paper in *Nature Methods*](https://doi.org/10.1038/s41592-026-03412-3).

### Teaching and writing

[Introduction to Agentic AI](https://continuingstudies.stanford.edu/courses/professional-and-personal-development/introduction-to-agentic-ai-how-intelligent-systems-reason-act-and-transform-work/20262_TECH-84) · Stanford Continuing Studies  
[Working with airborne measurements](https://github.com/SufianTA/sarp-student-guide/blob/main/04_icartt_loading.md) · NASA SARP student guide  
[Systems Thinking Is Vital in the Age of AI](https://spectrum.ieee.org/systems-thinking-vital-in-ai) · *IEEE Spectrum*
