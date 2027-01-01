![Sufian · AI infrastructure and scientific computing](signal.svg)

I lead AI infrastructure programs at **Google Cloud** and am a research affiliate at [MIT CSAIL](https://www.csail.mit.edu/). I teach [Introduction to Agentic AI](https://continuingstudies.stanford.edu/courses/professional-and-personal-development/introduction-to-agentic-ai-how-intelligent-systems-reason-act-and-transform-work/20262_TECH-84) at Stanford Continuing Studies and serve as a lead instructor at MIT Beaver Works.

### Two experiments you can run

**[Where did the extra power come from?](https://github.com/SufianTA/powergrid-validation)**

I made two copies of a power grid simulation and changed a single line reading in one copy. Every bus voltage still agrees. Run `python -m gridterm` from the repository to see if you can spot where the two results diverge.

<details>
<summary>See what GridTerm found</summary>

Branch 2, at the end connected to bus 7, reports an extra **2.5 MVAr** of reactive power. GridTerm checks each reading against the original grid model, so it can tell you which export to investigate.

</details>

**[How cold was the flight?](https://github.com/SufianTA/sarp-student-guide)**

I wrote this exercise for NASA’s Student Airborne Research Program. Start with [five rows of synthetic flight data](https://github.com/SufianTA/sarp-student-guide/blob/main/practice/flight.csv). Can you find the two different ways a measurement went missing?

<details>
<summary>Check your answer</summary>

The thermometer has no reading at second 2. At second 3, the entire row is missing. The four usable readings average **9.5 °C**. Run `python practice/flight.py` from the guide to check the arithmetic.

</details>

### Research and writing

- [ToolUniverse](https://github.com/mims-harvard/ToolUniverse) connects AI agents to scientific tools and databases. I coauthored the [paper in *Nature Methods*](https://doi.org/10.1038/s41592-026-03412-3).
- [Systems Thinking Is Vital in the Age of AI](https://spectrum.ieee.org/systems-thinking-vital-in-ai) · *IEEE Spectrum*
- [Measurement notes](https://github.com/SufianTA/measurement-notes) · Three examples small enough to check by hand
