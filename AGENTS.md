# Mandatory shared development standards

The authoritative source is [Upshaw HA Design and Development Standards](https://github.com/danupshaw/Upshaw-HA-design-and-development-standards).

Before any design, development, testing, maintenance or release work, retrieve the current default-branch README, AGENTS.md and all applicable standards from that repository using authenticated access if necessary. Record the exact reviewed commit and declared version in the development handoff or release record. Apply mandatory and relevant conditional requirements; document departures from recommendations. Do not maintain duplicate copies of shared standards here. Project-specific instructions supplement the master standards; only explicitly owner-approved exceptions override them. Disclose conflicts or inability to retrieve the standards; do not assume compliance or publish unverified work. Updating the master does not automatically modify this application.


## Applicability
Apply shared design, development, testing, release, branding and documentation principles where relevant to this project. Home Assistant-specific requirements apply only to actual Home Assistant functionality or distribution; preserve platform and hardware-specific requirements.

## Project-specific requirements and source documents

Read these local documents alongside the central standards before starting relevant work. Retain approved project design and architecture; distinguish shipped behavior, approved scope, historical evidence and unapproved roadmap proposals. Where older notes conflict with newer approved decisions, follow the latest approved decision; resolve genuine conflicts with the owner. Do not replace project-specific requirements with generic design defaults.

- Read [README.md](README.md) for the project's ESP32 electronics-development and reverse-engineering scope. No detailed project-specific development plan is checked into the default branch yet. Retrieve the owner's approved development brief before any implementation and retain hardware-specific requirements; do not assume the master HA UI rubric alone defines the project.
