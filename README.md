# ⚡ Electronic Components Learning Lab

An interactive, beginner-friendly Streamlit web application for undergraduate
Physics and Electronics students taking their first look at electronic
components.

## 📖 Project Overview

This is a single-file Streamlit application built as a self-contained virtual
learning laboratory. It covers 16 core electronic components, each with a
plain-English explanation, a schematic symbol, key facts, and — where it
makes sense — a live interactive calculator or simulator driven by real
Python physics formulas (not hard-coded results).

No external APIs, AI models, databases, or internet services are used. The
whole app runs locally with just `streamlit`, `pandas`, and `matplotlib`.

## ✨ Features

- **🏠 Introduction** — what an electronic component is, an electricity-basics
  primer (voltage/current/resistance/power) using a water-pipe analogy, and
  the active vs. passive distinction.
- **🔧 Components Explorer** — expandable cards for all 16 components, each
  showing a symbol, unit, common values, applications, a beginner-friendly
  explanation, a safety note, and (for 15 of the 16) an inline interactive
  calculator/simulator.
- **📊 Component Comparison** — filter components by category (active,
  passive, energy storage, switching, protection, sensing, etc.) and compare
  any selection side-by-side in a table.
- **🎛️ Interactive Simulator** — a central hub to pick any component and play
  with its live model.
- **🔬 Practical Applications** — expandable cards showing how components
  combine inside smartphones, computers, audio systems, cars, home
  electronics, and security systems.
- **🧪 Troubleshooting Lab** — 5 realistic beginner troubleshooting scenarios
  with multiple-choice questions and immediate, explained feedback.
- **📝 Quiz** — 10 multiple-choice questions (3 options each), scored out of
  100%, with a review of correct/incorrect answers, a progress bar, balloons
  for high scores, and a retake option.
- **Dashboard header** — quick stats (components covered, calculators,
  troubleshooting cases, quiz questions) shown via `st.metric()` on every page.

## 🎯 Learning Objectives

By the end of this module, a student should be able to:

1. Explain what an electronic component does at a conceptual level.
2. Distinguish active components from passive components.
3. Identify the schematic symbol and typical unit of measurement for each
   of the 16 covered components.
4. Apply core formulas (Ohm's Law, capacitor/inductor energy, transformer
   turns ratio, LED current, fuse protection logic, op-amp comparator logic)
   to simple numeric problems.
5. Recognise how these components combine in real devices.
6. Reason through simple circuit troubleshooting scenarios.

## 🧩 Components Covered

Resistor, Capacitor, Inductor, Diode, LED, Transistor, Transformer,
Potentiometer, Switch, Fuse, Thermistor, LDR, Voltage Regulator, Operational
Amplifier, Integrated Circuit, Relay.

## ⚙️ Installation

```bash
pip install -r requirements.txt
```

## ▶️ Running the Application

```bash
streamlit run app.py
```

Then open the local URL Streamlit prints in your terminal (usually
`http://localhost:8501`).

## 🗂️ Project Structure

```
.
├── app.py             # The complete Streamlit application (single file)
├── requirements.txt    # Python dependencies
└── README.md           # This file
```

Inside `app.py`, code is organised into clearly separated sections:

- Page config and custom CSS
- Pure calculation functions (e.g. `ohms_law_solve`, `capacitor_energy`,
  `led_current_ma`, `fuse_is_blown`, `opamp_comparator_output`, …)
- The `COMPONENTS` data dictionary (one entry per component)
- Interactive `render_*` functions (one per component's calculator/simulator),
  each reusable across the Explorer and Simulator pages via a `key_prefix`
  so widget keys never collide
- Quiz and troubleshooting data
- Session-state initialisation
- Sidebar navigation and the top dashboard
- One block per page (Introduction, Explorer, Comparison, Simulator,
  Applications, Troubleshooting, Quiz)

## 🎓 Educational Use

This app is intended for classroom use, self-study, or as a lab companion
in an introductory electronics or physics course. All simulators use
**simplified, clearly-labelled educational models** — several components
(thermistor, LDR, voltage regulator, fuse) explicitly note where the model
is illustrative rather than a precise physical formula, so students
understand the difference between a teaching aid and real engineering
calculations.

## ⚠️ Safety Considerations

- The application **never** encourages experimenting with mains/household
  electricity.
- Components involving mains-adjacent risk (transformers, fuses) carry
  explicit safety warnings in their descriptions.
- All calculators are framed as educational tools, not real-world design
  references — several include an explicit note reminding students that
  real component behaviour depends on datasheets and proper engineering
  practice.

## 🚀 Future Improvements

- Add a second module covering combinational and sequential digital logic
  circuits built from these components.
- Add printable/exportable student progress reports.
- Add drag-and-drop circuit building with live simulation.
- Add colour-band resistor value decoding as a dedicated mini-tool.
- Add audio/video embedded explainers for visual learners.
