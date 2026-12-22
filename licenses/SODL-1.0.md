# Semiqlassical Open Derivative License (SODL)

Version 1.0

## Preamble

This license lets people use, change and share software, publications and data of every kind, including experimental and biological data. It permits training artificial intelligence (AI) models on the work under the Open Weights requirements of Section 5.3. No one may use the work to build, train or improve a Closed Model. [Section 1](#1-definitions) defines AI Model (1.5), Open Weights (1.7), Closed Model (1.10) and Closed Model Owner (1.11).

If you are not a Closed Model Owner, you may use any tool with the work, including one that runs on someone else’s Closed Model. Subject to Section 5, you may keep what you make private, license it or sell it.

Full copyleft applies to each line of business primarily devoted to earning revenue from Closed Models the business owns or controls (Section 1.11). For each qualifying operation, the owner must share what it makes from the work on these same terms and conduct any training on the work in public from the first step.

The Open Weights requirements follow every generation of Derived Models, including models trained by distillation. The same rules apply whatever the model is called, including “superintelligence”.

This preamble explains the purpose of the license. The numbered sections below are the binding terms.

## 1. Definitions

**1.1 Work** means the material released under this License, and any part of it. It can be text, software, images or data of any kind, such as experimental, biological, clinical, environmental or sensor data, together with its metadata, annotations and documentation.

**1.2 Licensor** means each person or organization that holds rights in the Work and releases it under this License. Each contributor is a Licensor of its own contribution.

**1.3 You** means anyone who uses the Work or exercises any right under this License. An organization includes its Affiliates, subject to Sections 1.11 and 3.4 when determining the scope of duties specific to Closed Model Owners.

**1.4 Affiliate** means an entity that controls, is controlled by, or is under common control with another. Control means holding more than 50% of the voting interests, or having the power in fact to direct management.

**1.5 AI Model** means any computational model trained or fitted, in whole or in part, on data to produce outputs from inputs. It covers all forms of machine learning, including neural networks, regression models, decision trees, ensembles, support vector machines and nearest-neighbor models. A model qualifies even if its sole task is to classify, rank, score, cluster or predict.

Outputs include text, code, images, audio, video, data, predictions, recommendations, decisions, plans and actions. Examples include large language models, multimodal models and scientific models that generate, design or predict sequences, structures, molecules or other research data.

This definition applies whether the model operates alone, consists of multiple trained components working together or forms part of a larger system. Each version of a model is a separate AI Model. Merely calculating or reporting descriptive statistics, such as counts or averages, without fitting or updating a model does not create an AI Model.

For purposes of this License, a model’s functions determine whether it meets this definition, regardless of its architecture, degree of autonomy or claimed level of intelligence. The same test applies to models described as foundation models, artificial general intelligence (AGI), superintelligence or artificial superintelligence (ASI). No present or future label for a model or the system containing it, including a claim that it falls outside the category of AI, changes this test.

**1.6 Weights** means all learned or fitted components of an AI Model, whatever their form or name. These include parameters, coefficients, adapters, embeddings, learned rules, tree structures, thresholds, cluster centers, support vectors and any examples the model retains as part of its decision rule. Weights also include the tokenizer, configuration and inference code needed to run the model at full quality.

**1.7 Open Weights** means Weights that meet all three of these conditions:

(a) they are complete;

(b) any member of the public can download them free of charge and without individual approval; and

(c) their terms let the public run, study, modify and share them. The terms may require attribution, forbid unlawful or harmful use, or limit use by Closed Model Owners.

**1.8 Legal Bar** means a law, regulation or binding order that applies to a person or organization and forbids them to publish particular Weights. A contract, company policy, trade secret or commercial interest is not a Legal Bar. Neither is a limit they brought on themselves, such as by Training on data they may not publish. A Legal Bar covers only those Weights, and only while it lasts. Anyone relying on one must publicly name the law and publish everything the law allows.

**1.9 Make Available** means to give anyone else access to something, other than people inside the same organization, by sale, license, download, product, hosted service, API or any other network interface.

**1.10 Closed Model** means an AI Model whose Weights are not Open Weights, whether it is Made Available or used only internally, unless a Legal Bar is the only reason. An AI Model is not a Closed Model while it is only being built and tested.

**1.11 Closed Model Owner** means a person or organization that, directly or through one or more Affiliates, owns or controls the commercial rights to one or more Closed Models and conducts an operation whose principal commercial activity is bringing those models or their capabilities to market for revenue. Both conditions must be met. Throughout this License, the person or organization is a Closed Model Owner only for activities by or on behalf of a qualifying operation.

(a) **Scope.** Assess each distinct line of business as a separate operation, even within a single division. A product or service forms a distinct operation if it has a commercial objective of its own and a sustained commitment of resources to that objective. Apply this test even within a group of related offerings. Assess a feature or side project that fails this test with the operation it supports.

Consider how the offering is marketed, the customers it serves, its revenue targets and the staff time and computing resources committed to it. No separate legal entity, management, budget, staff, price or financial reporting segment is required.

Assess all functions serving the same operation together, even if different divisions or Affiliates hold the rights, develop or host the model, sell access or collect payment. Include work performed for the operation by contractors. An internal reorganization alone does not affect the operation’s status or the treatment of its prior activities under this License.

(b) **Commercial activity.** Count licensing those Closed Models, selling access to them and commercializing products or services whose principal value to users comes from those models’ capabilities or outputs. This includes subscriptions, APIs, embedded services and advertising-funded offerings, whether provided directly or through others. If a service forms a distinct operation under paragraph (a), assess its value to users separately even when it is bundled with a larger product. Using a model internally or as an incidental feature does not by itself count.

(c) **Principal activity.** The activities in paragraph (b), taken together, must be the main commercial undertaking of the operation being assessed. Compare them with that operation’s other activities, including its work on models with Open Weights. Weigh together the share of external revenue each activity generates, the employee and contractor time devoted to it, and its operating expenses, including computing costs. Exclude revenue, time and expenses attributable to other operations, however large their share of the division’s or group’s business. No single factor controls. No fixed percentage, minimum revenue or headcount applies.

(d) **Evidence.** Use ordinary business records covering a period that fairly reflects the operation’s commercial activities at the time of the conduct in question. In a dispute, the court may determine the appropriate period based on the facts of the case. Count each sale outside the organization and its Affiliates once, regardless of which entity records it. Attribute bundled and advertising revenue to the operations that generate it and shared staff time and expenses to the operations they support. Use a reasonable and consistent basis for each allocation. If the operation is new, has little or no revenue or has materially changed direction, give particular weight to current staffing, committed operating expenses and customer contracts. Assess actual operations regardless of labels, internal transfers or outsourcing.

(e) **Unrelated narrow models.** Disregard a model for this test if its capabilities are confined to a single narrow task, it is not a Derived Model under Section 1.16 and no Training Use of the Work contributed to building or improving it. Restricting a more capable model’s use or interface to one task is insufficient.

(f) **Use and control.** Control of commercial rights includes the power to decide who may commercially exploit a model, for example under an exclusive license. Subscribing to, calling or fine-tuning another party’s model through its service does not by itself confer control. Employment or a minority investment alone is insufficient.

The restrictions on providers in Section 4.3 and the rules for training and Derived Models in Section 5 apply regardless of whether this definition is met.

**1.12 Closed AI System** means any system that uses a Closed Model to produce outputs or take actions, directly or through another system, regardless of what the system is called. Examples include chatbots, agents, applications, pipelines and services. Using such a system does not by itself make anyone a Closed Model Owner (Section 1.11).

**1.13 Train** means to use material, or any signal computed from it, to fit an AI Model or to create, set, adjust, select or combine its Weights. It includes pre-training, fine-tuning, reinforcement learning and distillation, and building datasets or synthetic data for any of these.

**1.14 Extract** means to take information or data from the Work by automated means. It includes copying, scraping, parsing, indexing, embedding, retrieving, summarizing, translating and analyzing, whether the result is stored or held only briefly in a model’s context.

**1.15 Derivative Work** means a work based on the Work that needs the Licensor’s permission under copyright law, such as a modification, adaptation or translation, or a program that includes part of the Work. For data, it also means a dataset that contains a substantial part of the data, or that was made by cleaning, annotating, converting or combining it, whether or not copyright applies.

**1.16 Derived Model** means an AI Model that:

(a) was Trained on the Work, on a Derivative Work, or on a dataset containing either;

(b) was built from the Weights of another Derived Model, in whole or in part, such as by fine-tuning, merging, pruning or quantizing; or

(c) was Trained with the help of another Derived Model, such as by distillation, or on its outputs, scores, labels or synthetic data.

This applies at every generation. A model is a Derived Model however many steps separate it from the Work, and whoever built it. A model is not a Derived Model merely because its training data contained outputs that its builder did not know, and could not reasonably have found out, came from a Derived Model.

**1.17 Training Use** means any step that uses the Work, or anything computed from it, toward fitting an AI Model or creating, setting, changing, selecting or combining its Weights. Each of these steps is Training Use on its own:

(a) collecting, downloading, copying or storing the Work for Training;

(b) cleaning, filtering, tokenizing, embedding or converting it, or building a dataset or synthetic data from it;

(c) computing activations, losses, gradients, rewards, scores, labels, statistics or any other signal from it for Training; and

(d) using any of those to set, adjust, select, merge or prune Weights.

**1.18 Public Project** means a project that anyone can follow from its first step, free of charge and without approval. It publishes each of these as the project goes along:

(a) what data it uses, and where the Work is used;

(b) the code used to prepare the data and to Train; and

(c) every version of the Weights that it keeps, as Open Weights.

**1.19 Reasonable Time** means the time that the legal standards of the place where a dispute is heard would allow for the step in question. If no case has been filed, the law that governs this License decides. The time starts with the event or written notice that triggers the duty. It does not include delay that the person could have avoided.

## 2. Rights you receive

**2.1 Copyright.** Each Licensor grants You a worldwide, royalty-free, non-exclusive license to use, run, copy, modify and Make Available the Work and Derivative Works, for any purpose, including commercial purposes, provided that You meet the conditions in Sections 3, 4.3 and 5. Copying outside those conditions is not licensed, except where Section 4.5 allows it. This includes copying the Work into training data, a search index or a model’s context. The license lasts as long as the rights in the Work last, unless it ends under Section 7.

**2.2 Recipients.** Anyone who receives the Work from You receives a license directly from each Licensor, on these same terms. You may not sublicense the Work, except as part of a Derivative Work under Section 5.2.

**2.3 AI use and training.** If You are not a Closed Model Owner, You may use any AI system with the Work as Section 4 describes, and You may Train an AI Model on the Work if You follow Section 5. Section 3 sets out what a Closed Model Owner may do.

**2.4 Patents.** Each Licensor grants You a royalty-free license under the patent claims it can license that its contribution to the Work necessarily infringes. This patent license ends if You bring a claim against anyone alleging that the Work infringes a patent.

**2.5 Database rights.** Where the Work is protected by database rights, the permissions and limits in this License apply to those rights too.

**2.6 Everything else is reserved.** This License grants no trademark rights and no right to suggest endorsement. A Licensor may offer its own material under other terms by separate agreement.

## 3. Full copyleft for Closed Model Owners

**3.1 Open use only.** A Closed Model Owner may use the Work only on the terms of this section. Section 3.8 adds a stricter rule for Training. It may read, run and copy the Work, and may make things from it only if they are open as Section 3.2 requires. As an ordinary customer, it may also use a Derivative Work that an unaffiliated person offers to the public.

**3.2 Everything it makes must be open.** This covers every Derivative Work and Derived Model, and every dataset, finding, invention or other result built from information it Extracted from the Work. It applies whether the result is a model, software, a publication, data or anything else. The Closed Model Owner must:

(a) license all of it under this License;

(b) publish all of it to the general public, free of charge, with its complete source code, editable files, full data or Open Weights, whichever fits the result;

(c) do so before using it for anything other than building and testing it, even if it is used only internally; and

(d) not enforce any patent on it against anyone who follows this License.

**3.3 No closed models.** A Closed Model Owner may not use the Work, or anything it makes from the Work, to build, Train or improve a Closed Model.

**3.4 Scope of the duties.** The duties of a Closed Model Owner extend to divisions, Affiliates, employees, contractors and agents only to the extent they act for a qualifying operation under Section 1.11, directly or through an intermediary. Independent work remains subject to the terms for everyone else, even when it shares staff, infrastructure or management with a qualifying operation. The same applies to personal use unconnected with that operation.

**3.5 Becoming an owner.** This section applies to each operation from the day You qualify as a Closed Model Owner for that operation under Section 1.11. Within a Reasonable Time You must publish the closed results of that operation covered by Section 3.2 or stop using and distributing them. You must move any unfinished Derived Model of that operation into a Public Project or delete it.

**3.6 Ceasing to be an owner.** The duties specific to a Closed Model Owner stop applying to an operation when You cease to meet either condition in Section 1.11 for that operation. Responsibility for earlier breaches and the obligations that apply to everyone continue.

**3.7 No workarounds.** A Closed Model Owner may not have someone else make a closed work for it from the Work, and You may not make one for it. An owner that pays for, funds or buys the results of someone else’s private Training Use is treated as having done it itself. You may not knowingly supply the Work to anyone so that it can be used to Train a Closed Model. Publishing or selling the Work or a Derivative Work to the general public does not breach this section. Neither does using a Closed Model Owner’s service as Section 4 allows.

**3.8 Training only in public.** A Closed Model Owner may take a step of Training Use only inside a Public Project. The project may last as long as the owner likes. The owner has no permission to prepare, test or Train in private first. Private Training Use is a breach from its first step, whatever the owner plans, says or later publishes.

**3.9 One place only.** Outside the Public Project, the Work and anything computed from it may not be in any data, code or system that the owner uses to build a Closed Model. Finding it there is a breach, even if no model has come out of it. The same applies to the Derived Model and its outputs.

**3.10 Statement with each Closed Model.** If a step of Training Use has ever been taken by or for a qualifying operation, even before it qualified, the Closed Model Owner must publish a statement with each Closed Model subsequently Trained by or for that operation while it qualifies. A senior officer must sign it. It must say that neither the Work, nor anything computed or derived from it, was used to build that model.

**3.11 Who must prove it.** If a Licensor gives reasonable evidence that the Work was used outside a Public Project by or for a qualifying operation, the owner must show from its records which Closed Models were Trained without using the Work. This duty covers only Closed Models Trained by or for that operation after the Work was first obtained by or for it. Reasonable evidence includes:

(a) collection of the Work by the owner’s training crawlers or data systems, with no Public Project;

(b) a detection mark from the Work appearing in a Closed Model or its outputs; or

(c) a missing or false statement, or a gap in the records that Section 7.7 requires.

The Licensor may ask for an independent expert, bound to confidentiality, to check the records. The owner pays if a breach is found, and the Licensor pays if not. If the owner cannot clear a Closed Model within a Reasonable Time after a written request, that model is treated as a Derived Model and Section 7.4 applies, as far as the law allows.

## 4. Using the Work with AI tools

**4.1 Users are free to use any tool.** If You are not a Closed Model Owner, You may use any AI system with the Work, including a Closed AI System. You may use it to read, search, analyze, summarize, translate and learn from the Work, and to build or change things with it.

**4.2 What You make.** AI help does not change Your rights or duties. If the result is a Derivative Work, Section 5.2 applies. If You are not a Closed Model Owner, facts, ideas and skills You learn from the Work are free to use. Section 10 adds terms for data.

**4.3 Limits on service providers.** When You use a Closed AI System, each provider that processes the Work for You, including any upstream provider, may do so only as needed to answer Your request. This applies whether or not the provider is a Closed Model Owner. It may not:

(a) Train or improve any AI Model, or take any other step of Training Use, with the Work, with inputs that contain it, or with outputs drawn from it;

(b) keep the Work longer than it needs to serve You or the law requires, or add it to any dataset; or

(c) use the Work for any purpose of its own. A copy obtained independently remains subject to the other terms of this License, including Section 3 where applicable.

**4.4 Service terms cannot widen this.** You cannot give a provider rights in the Work that You do not hold. Accepting its terms, or leaving a training setting switched on, gives it none. You are not responsible for a provider’s breach of Section 4.3, unless You supplied the Work so that it could Train on it.

**4.5 Limited exceptions.** Despite Section 3, a Closed Model Owner may also provide:

(a) Hosting: storing, transmitting, displaying or security-scanning the Work as a service to You or a Licensor; and

(b) Search: indexing the Work only to show a link, a title and a short excerpt, and not to generate an answer.

Neither exception permits Training, or any Extraction beyond what the exception needs.

## 5. Your own works, and copyleft for AI models

**5.1 Copies of the Work.** An unchanged copy of the Work stays under this License. You may not charge for the license.

**5.2 Your Derivative Works.** If You are not a Closed Model Owner, You may keep Your Derivative Works private, make them proprietary, sell them, or license them on terms You choose. You need not publish their source. This applies equally to individuals and organizations. A Closed Model Owner must follow Section 3.2 instead. There are two limits:

(a) whatever terms You choose must keep Sections 3, 4.3, 5.3, 5.4 and 5.8 to 5.12 in force for the material taken from the Work; and

(b) You may not use a Derivative Work, or give anyone permission to use it, to build, Train or improve a Closed Model.

**5.3 Derived Models.** This section applies to a Derived Model even when it is embedded in software, a device, a product or a service that You may keep proprietary under Sections 5.2 or 10.3.

For this section, a model is **embedded** if it is supplied as a component or if any feature runs it or causes it to run, directly or indirectly. The model may be bundled with the product or loaded separately. It may run locally, remotely or across multiple systems. This includes calls through an API, harness, wrapper, plug-in, agent, gateway, pipeline or any other intermediary, alone or in combination. The same rules apply regardless of who hosts the model or holds its Weights.

You give someone access to a Derived Model when You enable them to use a feature that invokes it on their behalf, even if it runs automatically, in the background or in batches and they receive only a result, decision or action. When You give that access to anyone outside Your organization, You Make the model Available under Section 1.9. Sharing a previously generated output alone does not give access to the model.

Calling a model does not by itself make it a Derived Model under Section 1.16 or make You a Closed Model Owner under Section 1.11.

If You build a Derived Model, or Make one Available, You must do all of the following, whether the model is sold, shared or used only internally:

(a) publish its Weights as Open Weights before it is used for anything other than building and testing it;

(b) license those Weights under this License;

(c) state publicly that the model was Trained on the Work, or descends from a model that was, with a link to the Work and to this License; and

(d) have everyone You give direct or indirect access to the model, including through an API or any feature described above, agree to Sections 5.3, 5.4 and 5.8 to 5.12 as terms that a Licensor can enforce.

The same duties apply to every later version, and to every Derived Model built from it, whoever builds it. If the Weights are already published as Open Weights, a link to them meets (a). You need not publish a model that You never used beyond building and testing it, and that You delete when You stop working on it. A Closed Model Owner may not rely on this exception. If a Legal Bar prevents You from meeting (a), You must meet it as far as the law allows.

**5.4 Open stays open.** No one may use the Work, a Derivative Work, or a Derived Model, its Weights or its outputs, to build, Train or improve a Closed Model, or for any other step of Training Use toward one. This applies whether the model is sold, given away or used only internally, and whether or not its purpose is commercial. It binds the organization that built the Derived Model, its Affiliates and its successors in the same way as everyone else. Owning the Derived Model, or publishing an open version of it, does not permit a closed one. Building an application or agent that calls a Closed Model is not building one. Fine-tuning a Closed Model through its owner’s service is.

This License places no other limit on the outputs of a Derived Model, except where an output reproduces a protected part of the Work.

**5.5 Separate works.** Storing or distributing the Work beside independent works does not bring those works under this License. Neither does linking to it or lawfully quoting it.

**5.6 Notices.** You must keep all copyright notices, this License or a link to it, and any machine-readable rights reservation supplied with the Work. If You changed the Work, say so and give the date. In a Derivative Work, it is enough to put these in the documentation or credits.

**5.7 No added limits.** You may not add legal terms or technical measures that stop others from doing what this License allows with the Work itself or with a Derived Model. Section 5.2 governs Your own Derivative Works.

**5.8 The process is covered, not only the model.** This License controls what You do with the Work before and during Training. Every step of Training Use needs permission at the moment You take it, even if the Work is held only briefly. It does not matter whether the finished Weights contain, store or can reproduce the Work, or whether a court would treat them as a copy or a derivative work.

**5.9 Permission depends on the outcome.** You may take a step of Training Use only toward a model that You will publish as Section 5.3 requires. Access to the Work, and every copy or computation made for Training Use, is permitted for that purpose alone. A plan or promise to publish is not enough. If the model is used for anything other than building and testing it before it is published, that permission is treated as never having been given, as far as the law allows.

**5.10 Location does not matter.** These limits apply wherever a step takes place. Training in one country and using or offering the model in another does not avoid them. Anyone who Makes Available a model, knowing that it was built in breach of this License, is also in breach.

**5.11 No time limit on building.** Building a Derived Model may take as long as it needs. A Closed Model Owner must build it in public, as Section 3.8 requires. Until its Weights are published, it may be used only for building and testing it. If You abandon it before then, You must delete it, every copy of the Work held for Training Use and everything computed from the Work for that purpose.

**5.12 Testing is narrow.** Testing means measuring the model itself. Using it for real work, even inside an organization, is not testing. Neither is using it to build, guide, compare or tune another AI Model.

## 6. Reserved rights and acceptance

**6.1 Text and data mining.** Each Licensor expressly reserves all rights to text and data mining of the Work, including under Article 4(3) of Directive (EU) 2019/790 and the national laws that implement it. The only text and data mining allowed is what this License expressly permits.

**6.2 Conditions and promises.** Sections 3, 4.3 and 5 limit the scope of the copyright license in Section 2.1. They are also separate contractual promises, given in exchange for access to the Work. Copying, changing or distributing the Work outside those limits is infringement. Any breach is also a breach of contract, as far as the law allows. The contractual promises go beyond copying. They include promises to publish Weights, to keep records, and not to compute with the Work toward a Closed Model.

**6.3 Acceptance.** You accept this License when You click to agree to it. You also accept it by using, copying, modifying, Extracting from, Training on or Making Available the Work after You have notice of it. This License, a link to it, or a machine-readable reservation supplied with the Work is notice. If You do not accept, You have only the rights the law gives You without a license.

**6.4 Rights the law protects.** This License does not restrict any use that the law protects even against a contrary agreement.

## 7. Termination and enforcement

**7.1 Automatic end.** Your rights end automatically if You break this License.

**7.2 Time to fix.** Your rights return if You fix the breach within a Reasonable Time after learning about it. This does not apply to a Closed Model Owner, or to a second breach involving the same Work.

**7.3 Recipients.** People who received the Work from You keep their rights as long as they follow this License.

**7.4 Models Trained in breach.** Anyone who Trains or builds an AI Model in breach of this License, whether from the Work or from a Derived Model, must do one of the following within a Reasonable Time after written notice:

(a) publish all of that model’s Weights as Open Weights; or

(b) stop using it and Making it Available, and delete the model and all training data taken from the Work or from a Derived Model.

If a Closed Model Owner makes any other closed work from the Work, it must, within the same Reasonable Time, publish it as Section 3.2 requires or stop using and distributing it.

This is in addition to damages and any other remedy the law provides.

**7.5 Who may enforce.** Any Licensor may enforce this License for its own contribution. A Licensor may also directly enforce the terms that Sections 5.2, 5.3 and 10.4 require others to pass on. If a Closed Model Owner does not publish something this License requires it to publish, any member of the public may ask a court to order publication, but may not claim damages. No one else may enforce this License. You do not have to police or sue other people.

**7.6 What survives.** Sections 1, 3, 4, 5.3, 5.4, 5.8 to 5.12 and 6 to 10 continue after Your rights end. Giving up this License does not release a Derived Model from them.

**7.7 Evidence of Training.** A Licensor may mark the Work so that Training on it can be detected. You may not remove those marks to hide Training. Anyone who takes a step of Training Use must keep a record of where they obtained the Work, when, and which models it was used for. They must keep it for as long as any of those models, or any model built from them, is in use. If a Licensor gives reasonable evidence that an AI Model was Trained in breach of this License, whoever built the model must answer in writing within a Reasonable Time. The answer must say whether the Work, a Derivative Work or a Derived Model was used, and where it was obtained. If they do not answer, a court may treat the evidence as correct, as far as the law allows.

## 8. No warranty and limited liability

**8.1** THE WORK IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, TITLE AND NON-INFRINGEMENT.

**8.2** TO THE EXTENT THE LAW ALLOWS, NO LICENSOR IS LIABLE FOR ANY DAMAGES ARISING FROM THIS LICENSE OR FROM USE OF THE WORK, EVEN IF TOLD THEY WERE POSSIBLE.

## 9. General terms

**9.1 Partial invalidity.** If a court finds part of this License unenforceable, that part applies as far as the law allows, and the rest stays in force. Each kind of Derived Model in Section 1.16, and each duty in Sections 3 and 5, stands on its own. For example, if these terms cannot reach a model Trained on another model’s outputs, they still reach a model Trained on the Work. No such finding gives a Closed Model Owner permission to make anything closed from the Work.

**9.2 Governing law.** The law of the place where the Licensor lives or has its main office governs this License, unless the Licensor names another law in the notice attached to the Work.

**9.3 Versions and stewardship.**

(a) **Applicable terms.** The version identified in the notice accompanying the Work governs that distribution. If the notice says “or any later version”, You may choose that version or a later version published under this Section. Publication of new or revised text does not, by itself, amend an existing license.

(b) **Authority.** Semiqlassical (https://github.com/semiqlassical) is the initial steward of this License. Only the current steward may publish later versions under the name “Semiqlassical Open Derivative License” or the abbreviation “SODL”. Each later version must preserve the purpose stated in the preamble.

(c) **Succession.** The current steward may appoint another organization as its sole successor by issuing a public notice signed by authorized representatives of both organizations. The notice must identify both organizations, state an effective date and record the successor’s acceptance of the role on the terms of this Section. The appointment takes effect on the stated date or upon publication of the signed notice, whichever is later. At that time, the successor alone assumes the steward’s authority and duties under this Section.

(d) **Continuity of existing licenses.** A change of steward does not constitute an assignment or novation of any existing license. It neither amends nor revokes any grant, and it confers no rights in the Work or independent authority to enforce this License. The terms governing each prior distribution continue to govern use and redistribution under that grant, including any choice of version under paragraph (a). All rights, obligations, liabilities, claims, defenses and remedies remain unaffected by the change. No new grant, acceptance of terms or replacement of notices is required solely because the steward changes.

**9.4 This text.** Anyone may copy and use this License unchanged. A changed version must use a different name unless the current steward publishes it under Section 9.3.

**9.5 Contributions.** Anything You submit for inclusion in the Work is released under this License, unless You clearly say otherwise.

**9.6 Combining with other material.** You may combine the Work with material under another license if You can follow both licenses. This License does not change the license of the other material.

## 10. Extra terms for data

**10.1 When this applies.** This section applies to any part of the Work that is data. It adds to the other sections.

**10.2 How data is protected.** Facts and measurements are often not protected by copyright. Where that is so, this License applies through any database rights, and as a contract with everyone who accepts it under Section 6.3. Access to the data is given in exchange for that agreement. Licensors do not claim to own facts. Anyone who obtains the same facts independently is not bound.

**10.3 Findings.** If You are not a Closed Model Owner, the findings, publications, products and inventions You make by studying the data are Yours, on the terms of Section 5.2. Findings, figures and summary statistics need not carry these terms if nobody could rebuild the data from them. This exception does not extend to a Derived Model or its Weights, even if the data cannot be reconstructed from them (Section 5.8). A Closed Model Owner must follow Section 3.2.

**10.4 Sharing data.** When You give the data to anyone, You must pass on the terms that apply. For the data itself, that is this License. For a dataset that is Your Derivative Work, it is the terms You chose, including what Section 5.2(a) requires. Have recipients accept the terms before access where that is practical.

**10.5 Citation.** If You publish findings based on the data, cite the Work, its version and its Licensors.

**10.6 Data about people.** This License gives no permission under privacy, health, genetic data or research ethics rules. You must follow those rules, and any consent or access conditions supplied with the data. Where they are stricter than this License, they prevail. You may not try to identify anyone in the data. If these rules or conditions would prevent a Derived Model from being published, You may not Train one on that data.

**10.7 Physical materials.** This License covers data only. It gives no rights in samples, cell lines, organisms or other physical materials.
