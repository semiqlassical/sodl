# Semiqlassical Open Derivative License (SODL)

**Version 1.0 · Working draft** · [Read SODL](licenses/SODL-1.0.md) · [Download the working text](https://raw.githubusercontent.com/semiqlassical/sodl/main/licenses/SODL-1.0.md) · [How to apply it](docs/applying.md)

> **Repository licensing**
>
> [Section 9.4 of SODL](licenses/SODL-1.0.md#9-general-terms) governs reuse of the SODL license text. Supporting documentation, examples and tools are distributed under the [MIT License](LICENSE).

SODL covers software, publications and data. Its Open Weights requirements follow models trained on a covered work and later models derived from them. These rules apply to everyone.

The extra duties in [Section 3](licenses/SODL-1.0.md#3-full-copyleft-for-closed-model-owners) apply when a line of business focuses primarily on earning revenue from Closed Models the business owns or controls. Section 1.11 weighs revenue, staff time and operating expenses within each distinct operation, even if it accounts for only a small share of company revenue.

For example, a cloud provider might sell access to its own Closed Model through an API. If the API service has its own commercial objective and sustained resources, assess it separately even when it shares a budget with cloud storage and both appear on one bill. Section 3 covers work by or for the qualifying service. Independent storage work remains under the ordinary terms.

[Section 1](licenses/SODL-1.0.md#1-definitions) explains which trained models qualify and how to tell whether their weights are open. The same definitions apply when a provider describes a model as “superintelligence” or “AGI”.

> **Which file should I use?** Copy [`licenses/SODL-1.0.md`](licenses/SODL-1.0.md) to adopt SODL.

## How SODL compares

**GPLv3 ties copyleft to sharing copies of covered software.** Recipients get the right to study, modify and redistribute it. **SODL ties copyleft to Derived Models and to what Closed Model Owners make from the work.** MIT allows proprietary redistribution with notices.

A company that primarily supports open-weight models and has an incidental closed-model feature can sell a modified program under proprietary terms if it preserves the SODL conditions in §5.2. If it also trains a model on that program, §5.3 generally requires it to publish the weights before putting the model to work, even if only employees use it.

| Question | [SODL 1.0 draft](licenses/SODL-1.0.md) | [MIT](https://opensource.org/license/mit) | [GNU GPLv3](https://opensource.org/license/gpl-3.0) |
| --- | --- | --- | --- |
| Can I keep software changes private? | Yes, unless you are a Closed Model Owner. Owners must publish covered changes before use beyond building and testing (§§3.2, 5.2). | Yes. | Yes, if you keep the modified program in-house (§2). |
| What if I distribute a modified program? | Preserve notices and specified conditions. Closed Model Owners must publish under SODL with source (§§3.2, 5.2, 5.6). | Keep the copyright and permission notices. You can use proprietary terms for your changes. | License the covered work as a whole under GPLv3. For binaries, provide access to the corresponding source (§§4–6). |
| What if I only offer network access? | Anyone providing access to a Derived Model, including by API, must obtain agreement to the terms listed in §5.3(d). | No source disclosure requirement. | Network interaction alone, without transferring a copy, does not trigger source sharing (§0). |
| Can I use the work to train a closed model? | No. The prohibition covers every training step (§§5.4, 5.8–5.9). | No specific AI training rule. | No specific AI training rule. |
| Must training be public? | Closed Model Owners must use a Public Project from the first training step, including data collection (§§1.17–1.18, 3.8). | No. | No. |
| When must I publish model weights? | Before using a Derived Model beyond building and testing, subject to §5.3. The rules follow later generations, including distillation (§1.16). | No express weight publication rule. | No express weight publication rule. |
| Can a provider train on work I submit to a closed AI tool? | No. Each provider may process it only to answer your request, regardless of its main business (§4.3). | No specific rule. | No specific rule. |
| What about research data? | Sets sharing terms, requires citation when publishing findings and bars attempts to identify individuals (§§10.4–10.6). | No data-specific terms. | No data-specific terms. |
| Is there an express patent grant? | Yes, for specified claims (§2.4). | No. | Yes, for contributors’ essential patent claims (§11). |

The table summarizes express license terms. Where a license is silent on AI training, its general conditions and applicable law may still matter.

## Which sections apply to me?

| If you want to… | Start here |
| --- | --- |
| Use the work with an AI tool | [Section 4](licenses/SODL-1.0.md#4-using-the-work-with-ai-tools) covers what you and the tool provider may do. |
| Modify, sell or share a work | [Section 5](licenses/SODL-1.0.md#5-your-own-works-and-copyleft-for-ai-models) explains which terms and notices must follow it. |
| Use the work as a Closed Model Owner | [Section 3](licenses/SODL-1.0.md#3-full-copyleft-for-closed-model-owners) sets out the publication requirements and the rules for training in public. |
| Train or distribute a model | [Sections 1.16–1.18](licenses/SODL-1.0.md#1-definitions) define which models and activities count. [Section 5](licenses/SODL-1.0.md#5-your-own-works-and-copyleft-for-ai-models) covers weights, testing and downstream models. |
| Publish or analyze a dataset | [Section 10](licenses/SODL-1.0.md#10-extra-terms-for-data) covers sharing data, citing it and handling data about people. |

The [numbered sections of SODL 1.0](licenses/SODL-1.0.md#1-definitions) contain the binding terms.

## Apply SODL 1.0

1. Include an unchanged copy of [SODL 1.0](licenses/SODL-1.0.md) with your work. For software, save it as `LICENSE` in your project.
2. Fill in the [notice](docs/applying.md#notice) with the year and copyright holder. While 1.0 is in development, include a link to the exact revision you distribute.
3. Use the relevant examples for [product terms](docs/applying.md#product-terms), [model cards and APIs](docs/applying.md#model-card-and-api-terms) or [web reservations](docs/applying.md#web-reservations).

The custom SPDX reference for this version is `LicenseRef-SODL-1.0`.

## Stewardship

[Semiqlassical](https://github.com/semiqlassical) is the current steward. Under [Section 9.3](licenses/SODL-1.0.md#9-general-terms), the steward can appoint another organization through a public notice signed by both organizations. A handover leaves the terms of existing distributions and the rights and duties of licensors and recipients unchanged.

The [earlier v1.0 release](https://github.com/semiqlassical/sodl/releases/tag/v1.0) preserves the text before the changes to the model definitions and stewardship provisions. If you received that text, refer to the license and notice supplied with your copy.

To report an ambiguity or propose a change, see [Contributing](CONTRIBUTING.md).
