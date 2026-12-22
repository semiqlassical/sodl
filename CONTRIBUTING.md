# Contributing to SODL

[Open an issue](https://github.com/semiqlassical/sodl/issues/new) with the license version and section number. Describe the situation, quote the wording in question and explain how different readings would affect someone using the work. If you have a proposed edit, include it.

## Documentation changes

For corrections to the README, [application guide](docs/applying.md) or examples, open a pull request against `main`. Link to the relevant license section so reviewers can compare the guidance with the terms. These supporting files use the [MIT license](LICENSE).

## Changes to the license

[Semiqlassical](https://github.com/semiqlassical) is the current steward under [Section 9.3](licenses/SODL-1.0.md#9-general-terms). Version 1.0 is still in development. When editing the working text, update the notice examples to link to the exact commit containing the revised wording. Preserve earlier tags and downloads so people can retrieve the terms they adopted.

## Recording a change of steward

Publish the signed notice required by Section 9.3(c) and keep it available alongside earlier notices. Identify both organizations, record the successor’s acceptance and state the effective date. Update the current steward in the README and this guide when the appointment takes effect. Keep existing distributions, license texts and notices intact.

## Releasing a new version

1. Add the proposed text as `licenses/SODL-<version>.md`. Compare it with the previous release. Explain each change by section and check it against the purpose in the preamble.
2. Update the version, custom license reference, notices and links together. Check that every section cited in the guide still matches the text.
3. Once the steward approves the wording, tag that commit as `v<version>` and create a GitHub release. Attach the new versioned file from `licenses/`.
4. Download the attachment and compare it with the file at the tag. Check the notice links against the tagged text.
