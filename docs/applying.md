# How to apply SODL 1.0

This guide accompanies the [working text of SODL 1.0](../licenses/SODL-1.0.md). The examples link to [revision `1e936ce`](https://github.com/semiqlassical/sodl/blob/1e936ce328f26a121aa9974334291b25a7091b2a/licenses/SODL-1.0.md) so recipients can retrieve the same wording even if the draft changes. If you use another revision, link to that exact text in each notice.

## Before you apply it

Check that you can license the material you plan to release. Identify any third-party material and review its terms alongside [Section 9.6](../licenses/SODL-1.0.md#9-general-terms). Check the terms of the host, publisher or app store you plan to use.

## Apply the license

1. Download [`SODL-1.0.md`](https://raw.githubusercontent.com/semiqlassical/sodl/1e936ce328f26a121aa9974334291b25a7091b2a/licenses/SODL-1.0.md). For software, save that file as `LICENSE` in your project. For a publication, link to the [versioned text](https://github.com/semiqlassical/sodl/blob/1e936ce328f26a121aa9974334291b25a7091b2a/licenses/SODL-1.0.md). This repository’s root `LICENSE` covers the supporting files under MIT.
2. Add the [notice](#notice) to your README, source files, title page or website footer as appropriate. Keep any existing notices and identify changes with their dates as described in [Section 5.6](../licenses/SODL-1.0.md#5-your-own-works-and-copyleft-for-ai-models).
3. For works you host online, see the [machine-readable reservation examples](#web-reservations).
4. Where practical, ask recipients to accept the terms before access. See [Section 6.3](../licenses/SODL-1.0.md#6-reserved-rights-and-acceptance).

## For datasets

- Put the notice in the README, the metadata record and any paper that describes the data.
- Check that the archive allows these terms. Where practical, ask recipients to accept them before downloading.
- Review [Section 10](../licenses/SODL-1.0.md#10-extra-terms-for-data) for citation, consent and access requirements, particularly for data about people.

## Notice

Replace `[year]` and `[name]` with the copyright year and holder. In the product and model examples, replace `[work]` with the title and link to the original work. Use a copy of SODL 1.0 that your readers can access. If you host the text yourself, update the links below to point to that unchanged copy.

`LicenseRef-SODL-1.0` is the custom identifier used in these examples.

```
Copyright (c) [year] [name]
Licensed under the Semiqlassical Open Derivative License, version 1.0.
Full terms: https://github.com/semiqlassical/sodl/blob/1e936ce328f26a121aa9974334291b25a7091b2a/licenses/SODL-1.0.md

Section 1 defines AI Model, Open Weights and Closed Model. The same
definitions apply to models described as AGI or superintelligence.

If you are a Closed Model Owner, anything you make from this work must be
fully open under the same license, even if you use it only internally.
You may train on it only in a project that is public from the first step.
Private training is not permitted, whatever you plan to publish later.
If a user gives this work to your AI tool, you may process it only to
answer that user, and may not train on it.

For everyone, Section 5.3 requires Open Weights before a Derived Model
is used beyond building and testing. This includes later models trained
by distillation. The license covers every step of Training Use, whether
or not the finished model contains the work.

Text and data mining rights are reserved, including under Article 4(3)
of Directive (EU) 2019/790.
SPDX-License-Identifier: LicenseRef-SODL-1.0
```

## Product terms

```
This product contains material from [work], licensed under the Semiqlassical
Open Derivative License, version 1.0.
Full terms: https://github.com/semiqlassical/sodl/blob/1e936ce328f26a121aa9974334291b25a7091b2a/licenses/SODL-1.0.md
For that material, you agree to Sections 3, 4.3, 5.3, 5.4 and 5.8 to 5.12
of that license, and its licensors may enforce them. You may not use this
product to build, train or improve a Closed Model, or for any step
toward doing so.
```

## Model card and API terms

Link to the public Weights and the original work. Section 5.3 also requires agreement from everyone you give access to, including through an API.

```
This model was trained on [work], or descends from a model that was.
Its Weights are licensed under the Semiqlassical Open Derivative License,
version 1.0.
Open Weights: [link to weights]
Full terms: https://github.com/semiqlassical/sodl/blob/1e936ce328f26a121aa9974334291b25a7091b2a/licenses/SODL-1.0.md
By using this model or its outputs you agree to Sections 5.3, 5.4 and
5.8 to 5.12, which the licensors of [work] may enforce. You may not use
either to build, train or improve a Closed Model, even for internal use.
```

## Web reservations

The [TDM Reservation Protocol](https://w3c.github.io/cg-reports/tdmrep/CG-FINAL-tdmrep-20240510/) example goes in the HTML head.

```html
<meta name="tdm-reservation" content="1">
<meta name="tdm-policy" content="https://github.com/semiqlassical/sodl/blob/1e936ce328f26a121aa9974334291b25a7091b2a/licenses/SODL-1.0.md">
```

The following `robots.txt` example uses the syntax from an [IETF draft](https://datatracker.ietf.org/doc/draft-ietf-aipref-attach/05/). Preserve any access restrictions your site already uses.

```
User-Agent: *
Allow: /
Content-Usage: train-ai=n
```

These examples signal a general reservation. Link to the full license so readers can check which uses it permits.
