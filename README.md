# Piezoelectric Energy-Generating Shoe

**FIRST LEGO League (FLL) Innovation Project | Team 4047: EnergizerZ**

This project explored a shoe insole that could turn the mechanical energy created while walking into electrical energy. The team investigated piezoelectric crystals, designed an insole concept, built an early prototype, gathered feedback from users and subject-matter experts, and documented a companion mobile-app concept.

> **Project status:** This repository presents the team's documented FLL concept and early prototype. It is not a finished or commercially validated product. The original app project files and application source code were not included in the materials provided for this portfolio.

## The problem

The team focused on situations where people may need to charge a device while away from a power source, such as during hiking, camping, or other outdoor activities. The project investigated whether energy from ordinary footsteps could be collected and stored for later use.

## The proposed solution

The concept used piezoelectric crystals placed in an insole. The project document explains that the crystals generate an electrical charge when placed under tension or compression. The intended system included:

- Piezoelectric crystals positioned in the insole.
- Wiring to carry the generated electrical energy.
- A battery to store energy.
- A shoe/sole design intended to protect the components while maintaining comfort and water resistance.

The team's first layout placed the battery around the heel/midsole area, with crystals distributed around it. After considering comfort and expert feedback, the team revised the concept and proposed moving the battery outside the shoe, near the Achilles tendon, attached with a Velcro-like strap.

## Prototype

The documented early prototype used **three piezoelectric crystals glued to an insole**. The project document describes the prototype as an early design intended to use the force from footsteps to generate electricity.

The images in [`media/`](media/) are extracted from the original project document. They include the prototype photograph, concept drawings, and explanatory diagrams. The original document is preserved in [`docs/`](docs/).

## Companion mobile application

The project document describes a companion app intended to display a user's step count and an estimated charge status. The team first worked with Thunkable, where the login screen worked but the step/charge screen did not function as intended. The document says the team then switched to **MIT App Builder** and used its pedometer feature.

An important limitation is recorded in the same document: the insole prototype did not yet measure steps or calculate its own charge. The displayed information was channelled from the user's device. The app's original project/source files were not present in the portfolio materials, so this repository documents the app but does not claim to contain or reproduce it.

## Design process and feedback

The team researched footwear materials, energy generation, comfort, waterproofing, and the way people walk. The project document records feedback from electronics engineers, a camping representative, a military representative, and a podiatric/physiotherapy professional.

Feedback raised questions about battery placement, compression, comfort, and safety. The team used that feedback to reconsider the battery location and make changes to the proposed design. The project also identified future work, including further calculations and engineering checks.

## My contribution

I worked on the project as part of Team 4047: EnergizerZ. My contributions included helping manage the project, coordinating team tasks, preparing the presentation script, and taking a lead role in presenting the project. This section can be expanded with specific technical tasks and examples as the portfolio is refined.

## Repository contents

```text
Piezoelectric-Shoe-Portfolio/
├── README.md
├── docs/
│   └── FLL-Project-Document.pdf
├── media/
│   ├── early-insole-prototype-photo.png
│   ├── gait-cycle.png
│   ├── insole-prototype-layout.png
│   ├── piezoelectric-effect-diagram.png
│   ├── shoe-design-concept-1.png
│   └── shoe-design-concept-2.png
└── research/
    ├── Electronics-Background-Notes.pdf
    └── Team-Energy-Research.pdf
```

## Further development

If this concept were continued, useful next steps would include:

1. Measure and record the electrical output produced by the prototype under repeatable conditions.
2. Develop and test a safe energy-storage and power-management design with qualified technical supervision.
3. Improve the insole's comfort, durability, and water resistance.
4. Connect the app to real sensor and battery measurements rather than relying only on step-count-based estimates.
5. Document test methods, results, failures, and design changes.

## Source documents

The repository includes the team's original project document and supporting research notes. The RDES robot-design and EV3 programming documents were intentionally left out because they relate to a separate FLL robotics project.

- `docs/FLL-Project-Document.pdf` — main project, prototype, app description, expert feedback, and proposed impact.
- `research/Team-Energy-Research.pdf` — early team research and brainstorming about energy use and generation.
- `research/Electronics-Background-Notes.pdf` — background notes on basic electrical components and circuits.

---

*Prepared as a portfolio presentation of a student FLL project. Technical claims are limited to what is described in the supplied project documents.*
