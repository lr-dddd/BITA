# LSAF

—Referring remote sensing image segmentation(RRSIS) aims to identify pixel-level regions that correspond to natural language descriptions in remote sensing images.Unlike conventional segmentation tasks, RRSIS requires jointly understanding object concepts, contextual entities, and spatial relationships described by referring expressions. However, existing methods generally follow a one-shot grounding paradigm, where
the encoded language representation is directly aligned with visual features to produce segmentation masks. Once the predictionis generated, these methods lack an explicit mechanism to verify whether the predicted region satisfies the complete semantic
constraints of the referring expression. To address this issue, we propose a Loopback Semantic Activation Framework (LSAF)
for RRSIS, which reformulates referring segmentation from one-shot grounding into a closed-loop semantic reasoning process.
Specifically, LSAF introduces a soft semantic decomposition mechanism that adaptively organizes language tokens into Target,
Reference, and Relation slots, transforming entangled textual representations into structured semantic states. The target semantics
are further aligned with the prompt space of SAM3 for conceptlevel visual grounding, while the reference and relation representations provide semantic evidence for evaluating grounding consistency. A semantic feedback mechanism is then introduced
to assess the agreement between the generated segmentation and the semantic interpretation, enabling iterative refinement
of semantic representations and progressive correction of ambiguous predictions. Extensive experiments on several remote
sensing referring segmentation benchmarks demonstrate that LSAF effectively improves segmentation accuracy, particularly
in challenging scenarios involving complex spatial relationships,dense objects, and semantic ambiguity.
