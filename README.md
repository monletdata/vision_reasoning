# Monlet · Visual reasoning from book figures

[Monlet](https://monlet.ai/) prepares human-reviewed data from licensed books for multimodal training and evaluation. Try two visual questions and inspect two figure descriptions below. The downloadable collections include the full questions, answer choices and annotations.

[Request a sample for your task](https://monlet.ai/#sample) · [Explore Monlet’s datasets](https://monlet.ai/#datasets) · [Hugging Face dataset](https://huggingface.co/datasets/monletdata/book-figure-samples)

## Public samples

| Collection | What each example contains | Download |
| --- | --- | --- |
| **Multimodal QA** | Figure, multiple-choice question, answer key and worked explanation | [32 examples · HTML](https://github.com/monletdata/vision_reasoning/raw/refs/heads/main/qa_examples.html) |
| **Multimodal Descriptions** | Figure, original book caption, short caption, detailed description and context | [50 examples · HTML](https://github.com/monletdata/vision_reasoning/raw/refs/heads/main/caption_examples.html) |

Open either downloaded file in a browser to browse by subject. The counts above describe these public examples only.

## Visual QA

These previews shorten the questions. Open the QA collection for the original wording and all ten answer choices per question.

### 1. Reading a network · Economics

<img src="assets/cooperation-network.jpg" width="340" alt="Green and orange nodes connected by gray edges.">

**Question.** Each green node earns 1 point for each green neighbor and loses 0.4 points for each orange neighbor. Count only direct connections. What is the total payoff across all green nodes?

<details>
<summary>Show the answer and reasoning</summary>

**22.8 points (option G).** The 12 green leaves earn 1 point each. Each of the three green hubs has four green neighbors and one orange neighbor, earning 3.6 points. The total is 12 + 3 × 3.6 = 22.8.

A result of 24 overlooks the three connections to the orange node.

</details>

### 2. Comparing columns over time · Sociology

<img src="assets/citation-age.jpg" width="680" alt="Annual citations by age group for two journals, ZV and EJPH, from 2003 to 2010.">

**Question.** For EJPH, which citation age group had the most citations across 2003–2010? In which year did the 0–5 group first exceed the 6–10 group?

<details>
<summary>Show the answer and table evidence</summary>

**6–10 years and 2008 (option H).** Use the EJPH columns on the right. The 6–10 group has the highest total at 8,096. From 2003 through 2007 the 0–5 group trails it. In 2008 the two columns read 1,373 and 1,128 respectively, the first reversal.

</details>

## Figure descriptions

Each record pairs an original caption with a short caption, a detailed description and context. The notes below highlight one relationship to verify in each image.

### 1. Following the arrows · Mechanical engineering

<img src="assets/rankine-cycle.jpg" width="480" alt="Steam Rankine cycle with arrows connecting the evaporator, turbine, condenser and pump.">

**Original caption.** Figure 4. Schematic diagram of steam Rankine cycle.

**Short caption.** Schematic diagram of the four main components and flow path in a steam Rankine cycle.

<details>
<summary>Check the direction of flow</summary>

The green arrows run from the evaporator to the turbine, then to the condenser and through the pump back to the evaporator. The black arrow marked W represents mechanical work from the turbine. A description that lists the four components can still reverse the flow or confuse the work arrow with the fluid path.

</details>

### 2. Matching price to quantity · Economics

<img src="assets/gasoline-market.jpg" width="540" alt="Supply and demand curves for gasoline, with dashed guides at three prices.">

**Original caption.** Figure 3.1.3: Graph shows an equilibrium in the market for gasoline. (CC BY 4.0, via [OpenStax](https://openstax.org/)). [License](https://creativecommons.org/licenses/by/4.0/).

**Short caption.** Supply and demand diagram illustrating market equilibrium, excess supply, and excess demand for gasoline.

<details>
<summary>Check the axes, units and curve labels</summary>

Point E marks equilibrium at 1.40 US dollars per gallon and 600 million gallons. At 1.20 US dollars per gallon, the upward-sloping supply curve gives 550 million gallons and the downward-sloping demand curve gives 700 million. Swapping those quantities would turn a shortage into a surplus.

</details>

## Working with Monlet

Choose a sample from our existing collections or [discuss a custom project](https://monlet.ai/#services).

- **Custom collection.** We source material for the subjects, figure types and tasks you specify.
- **Curation.** We select and organize records around your task, review their content and prepare them in the agreed format.
- **Annotation.** Domain specialists apply your labeling guidelines to your material, including visual questions, worked explanations and figure descriptions.

[Request a sample](https://monlet.ai/#sample) and tell us the subject, the task and one difficulty you want to test. For example, “Engineering diagrams where the model identifies the components but reverses the direction of flow.”

We can discuss available volume, delivery format, review criteria and source documentation. Ask for a rights summary for your intended use, including training, evaluation or redistribution.

## License

**Sample files.** The sample files in this repository (`caption_examples.html` and `qa_examples.html`) are provided for evaluation purposes and are licensed under the Apache License, Version 2.0. This license covers only the original content created by Monlet: the descriptions, questions, answer options, answers, explanations and page layout.

**Third-party content.** The figures, tables and original captions shown in the samples are taken from published books. They remain the property of their respective copyright holders and are used under the terms of each source's license. The Apache License does not apply to them.

**Full dataset.** The full dataset, and any data beyond the samples provided here, is not licensed under the Apache License or any other open license. Access and use are governed solely by a separate written license agreement with Monlet. No rights to the full dataset are granted by this repository.

For licensing enquiries, contact monletdata@gmail.com.
