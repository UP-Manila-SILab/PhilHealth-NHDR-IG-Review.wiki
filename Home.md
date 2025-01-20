<!-----



Conversion time: 0.28 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β40
* Mon Jan 20 2025 14:45:02 GMT-0800 (PST)
* Source doc: CDI IG build setup
* This is a partial selection. Check to make sure intra-doc links work.
----->


As reviewers of the  [Philippine CDI Implementation Guide for Integration with the National Health Data Repository (NHDR)](https://simplifier.net/Implementation-Guide-for-NHDR) we would like to be able to do the following (with the business reason denoted behind the dash):



* update the IG as FSH source code - to propose changes
* use the conventional HL7 publication toolchain to generate artefacts - to review and assess outcomes
* perform static quality checks - to prevent semantic issues early
* note and relate to the fsh code
    * issues discovered - to improve the code
    * requests for improvement and features - 

This should be ready by *Jun 2025*.

To achieve this, we intend to work in the following phases:



1. Ad-hoc
    1. create a single personal Github project.
    2. document the requirements raised in this text within the project’s issue tracker and wiki.
    3. download an existing copy of PHCDI.
    4. reverse engineer the JSON to FSH selectively using [FSH Online](https://fshonline.fshschool.org/). We will not use [GoFSH](https://github.com/FHIR/GoFSH) at this time.
    5. run the publisher build.
2. Organised
    6. Create a [Github organisation](https://docs.github.com/en/organizations). Ideally, this would be under [HL7 Philippines](https://hl7ph.org/).
    7. Create projects for PH Base, PH Core, PH Core Data for Interoperability, and NHDR IG.
    8. Break the existing single artifact into PH Base, PH Core, PH Core Data for Interoperability, and NHDR IG. We’ll take each item in the existing guide and put it in one of the four new ones.
    9. Scale and coordinate the builds to target external systems and servers.
3. Evolved (beyond June 2025, proposed)
    10. Create [Codespaces](https://docs.github.com/en/codespaces) to allow editing on the server side
    11. Add means to edit dynamic testing approaches (TestScripts, Inferno)
    12. Include dynamic testing approaches into the edit cycles