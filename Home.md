As reviewers of the  [Philippine CDI Implementation Guide for Integration with the National Health Data Repository (NHDR)](https://simplifier.net/Implementation-Guide-for-NHDR) we would like to be able to do the following (with the business reason denoted behind the dash):
update the IG as FSH source code - to propose changes
use the conventional HL7 publication toolchain to generate artefacts - to review and assess outcomes
perform static quality checks - to prevent semantic issues early
note and relate to the fsh code
issues discovered - to improve the code
requests for improvement and features - 
This should be ready by Jun 2025.
To achieve this, we intend to work in the following phases:
Ad-hoc
create a single personal Github project.
document the requirements raised in this text within the project’s issue tracker and wiki.
download an existing copy of PHCDI.
reverse engineer the JSON to FSH selectively using [FSH Online](https://fshonline.fshschool.org/). We will not use [GoFSH](https://github.com/FHIR/GoFSH) at this time.
run the publisher build.
Organised
Create a [Github organisation](https://docs.github.com/en/organizations). Ideally, this would be under [HL7 Philippines](https://hl7ph.org/).
Create projects for PH Base, PH Core, PH Core Data for Interoperability, and NHDR IG.
Break the existing single artifact into PH Base, PH Core, PH Core Data for Interoperability, and NHDR IG. We’ll take each item in the existing guide and put it in one of the four new ones.
Scale and coordinate the builds to target external systems and servers.
Evolved (beyond June 2025, proposed)
Create [Codespaces](https://docs.github.com/en/codespaces) to allow editing on the server side
Add means to edit dynamic testing approaches (TestScripts, Inferno)
Include dynamic testing approaches into the edit cycles