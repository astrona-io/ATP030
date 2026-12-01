<p align="center">
  <a href="https://astrona.io/courses/yaml-config-fundamentals">
    <img src="https://astrona.io/courses/yaml-config-fundamentals/banner.svg" alt="YAML & Config Fundamentals: course domains on Astrona" width="100%">
  </a>
</p>

# ATP030 — YAML & Config Fundamentals

An Astrona **training path**: a course track that groups training series
(`ATSxxx`) as its domains. Each stage in `path.yaml` is one domain and points
at the repository that teaches it. YAML & Config Fundamentals is an Astrona
course, not a certification exam, so the domains and weights are Astrona's
own and `examPreparation` is off. It belongs to the Core Concepts group of the
Foundation track and builds on Linux Fundamentals.

The learner writes valid YAML, spots its common traps, and reads the config
files used in containers and Kubernetes.

| Stage | Domain | Weight | Content | Status |
| --- | --- | --- | --- | --- |
| STG001 | Data Formats | 20 % | [ATS160](https://github.com/astrona-io/ATS160) | Draft, labs not yet run with `astrona test` |
| STG002 | YAML Syntax | 40 % | [ATS161](https://github.com/astrona-io/ATS161) | Draft, labs not yet run with `astrona test` |
| STG003 | Validating And Querying | 20 % | [ATS162](https://github.com/astrona-io/ATS162) | Draft, labs not yet run with `astrona test` |
| STG004 | Config In Practice | 20 % | [ATS163](https://github.com/astrona-io/ATS163) | Draft, labs not yet run with `astrona test` |

The course teaches YAML 1.2 and shows where tools that follow YAML 1.1, such
as PyYAML, read values differently. Labs and playgrounds run in an Ubuntu
24.04 virtual machine with pinned, checksummed tools: jq 1.8.2, yq 4.54.3,
yamllint 1.38.0, check-jsonschema 0.39.0, kubeconform 0.8.0, ruamel.yaml
0.19.1 and PyYAML 6.0.3. The sources are the YAML 1.2.2 specification
(<https://yaml.org/spec/1.2.2/>), the JSON specification (RFC 8259), TOML
1.0.0 and the manuals of jq, yq and yamllint.

The site picks it up through [astrona-content](https://github.com/astrona-io/astrona-content):
a file in `courses/` that points at this repository, and the content sync
builds the course — one section per stage, one module per `modules:` entry
of the stage repository's `astrona.yaml`. The course file
`courses/yaml-config-fundamentals.yaml` is not created yet.
