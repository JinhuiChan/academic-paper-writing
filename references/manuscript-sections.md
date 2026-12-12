# Drafting manuscript sections

## A title and abstract readers can find and understand

Choose a title that names the research object and the aspect studied. Include the setting if removing it would overstate the finding. Use recognizable search terms and expand unfamiliar acronyms. Select keywords that add useful indexing terms beyond those already in the title.

For a short abstract, work from seven questions. Combine the answers naturally within the venue's headings and word limit.

1. What practical or scientific decision makes the question matter?
2. What specifically remains unknown?
3. What did the authors investigate or propose?
4. How does the approach address that question?
5. What data, comparison, or argument tests it?
6. What is the most informative result, including any trade-off that changes its meaning?
7. How far does the evidence reach?

If the word budget is tight, cut background and secondary design detail before cutting the comparator or a material limitation. Make the abstract readable independently of the paper.

## Introduction and contributions

Start with a concrete situation in which the problem occurs and explain the consequence. Once the focus narrows, keep the rest of the introduction at that level. Make the next paragraph explain what the closest approaches can do and where uncertainty remains. An unanswered question about this study's setting can motivate the work even when the literature is too sparse to establish a field-wide gap.

Introduce the design by connecting each important choice to that question. End with contributions a reader can locate in the paper. For each, name the object, what the authors did, and the evidence or insight it provides. Combine overlapping contributions. Reserve a section roadmap for a structure readers would otherwise find difficult to navigate.

## Related work

Choose an axis of comparison that matters to the research question, such as the information available at inference. While reading, record each source's mechanism, assumptions, evidence, limitations, and relationship to the present work. Compare sources within a group before moving to the next. Acknowledge hybrids and discuss the closest work in detail.

Distinguish a limitation the source demonstrates from a setting it leaves untested. If only titles or citation records are available, use them to locate papers and verify the relevant passages before attributing findings. Keep the introduction's literature summary brief enough to leave room for the study itself.

## Methods, notation, and implementation

Orient the reader with the study design, inputs, outputs, and unit of analysis. Follow an observation or example through the procedure. In a computational paper, connect preprocessing, model components, objective, training, inference, and evaluation where applicable. In an observational study, describe selection, measurements, comparisons, and how potential confounders were handled.

Introduce an equation by stating what it computes. Define symbols, dimensions, indices, and assumptions before the reader needs them. Follow the equation with its role in the method. Keep notation consistent with existing macros. Move long derivations to an appendix when the main text can retain the assumptions and conclusion.

For experiments, specify the data source, splits, comparison methods, metric direction, aggregation, and relevant implementation settings supported by the materials. Check whether each baseline used the same protocol. Distinguish results reported in prior work from runs performed for the current study.

## Results, figures, and interpretation

Organize the section by questions. Identify the observation, make the comparison explicit, explain what might account for it, and state where the interpretation stops. In venues with a separate Discussion, move proposed explanations there. Select the numbers needed to convey the pattern and leave the full grid in the table.

| Proposed claim | Evidence to look for |
| --- | --- |
| A component contributed to the gain | A matched removal or replacement comparison |
| Performance held under noise | Defined perturbations, levels, and results across them |
| The method was faster | Comparable workload, hardware, timing boundary, and aggregation |
| The result transferred | A genuinely separate population, task, or test environment |

Give each visual one purpose. A diagram can expose a failure case or trace the architecture. A results plot can reveal a trend or a trade-off. Write a caption that identifies the groups, conditions, units, aggregation, and meaning of colors, markers, or intervals. Preserve unfavorable results and subgroup differences that affect the conclusion.

## Discussion and conclusion

Explain why the pattern matters for the original problem. State one plausible alternative interpretation and identify evidence that would distinguish it when appropriate. Connect each important limitation to the inference it weakens. End with the answer the reader can take away and, if helpful, the next precise question.

## Worked example from fictional notes

**Materials.** Two search configurations replayed the same 500 queries on one server. Median latency was 82 ms with the baseline and 61 ms with the revision. The 95th percentile was 210 ms and 238 ms, respectively. Both the cache and the ranking algorithm changed. The results table already has the label `tab:replay`.

**Results paragraph**

> The revised configuration reduced median latency but increased latency at the upper end of the distribution. On the same 500-query replay, median latency fell from 82 to 61 ms, while the 95th percentile rose from 210 to 238 ms (Table~\ref{tab:replay}).

**Discussion paragraph**

> The preferred configuration depends on whether the service prioritizes typical response times or delays in the slowest requests. Because the revision changed both caching and ranking, the replay cannot isolate the contribution of either change. Varying each component independently under the same workload would help explain the divergence between the two latency measures.

**Abstract sentence under a tight word limit**

> On a 500-query replay, the revision lowered median latency by 21 ms but raised 95th-percentile latency by 28 ms.

The results give the reader the measured values. The discussion explains the decision they inform. The abstract preserves both directions of change in a single sentence.
