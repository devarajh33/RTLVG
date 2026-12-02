# Real-Time Lecture Visual Generation (RTLVG)

A real-time assistive education system that listens to a lecturer's live voice, understands spoken concepts using Natural Language Processing (NLP), and generates animated visuals on a graphical canvas as the lecture unfolds.

## Abstract

Traditional lectures often challenge students who struggle to keep pace with spoken explanations or visualize abstract concepts. While existing visual generation tools (such as DreamCloud, DALL-E, and DeepAI) generate imagery from static text prompts, they cannot interpret live speech in real time. **Real-Time Lecture Visual Generation (RTLVG)** addresses this gap by combining live speech recognition, `spaCy`-based NLP, and procedural Canvas rendering to transform spoken lectures into dynamic visual aids. Evaluated through user testing on student engagement and learning outcomes, RTLVG explores how real-time NLP and visual computing can modernize technology-based education.

## Repository Structure

RTLVG_SOURCE_CODE/
├── main.py                        # Application entry point, audio-to-canvas loop, and UI controller
├── classLecture.py                # Lecture session state and context management
├── functoins.py                   # Core NLP parsing, concept extraction, and helper utilities
├── Point.py                       # 2D coordinate / node primitive definitions
├── Edge.py                        # Connector / relationship line primitive definitions
├── Shape.py                       # Composite geometric shapes and visual object builders
├── animation.py                   # Real-time canvas animation and transition routines
├── mic.png                        # Microphone status / UI icon asset
└── en_core_web_s...3-none-any.whl # Bundled spaCy English language model wheel



System Pipeline:-

[Lecturer Live Voice (Microphone)]
                │
                ▼
[Speech-to-Text & Lecture Context] ──► (main.py, classLecture.py, mic.png)
                │
                ▼
[NLP Concept & Relation Extraction] ─► (spaCy Wheel + functoins.py)
                │
                ▼
[Visual Primitive Construction] ─────► (Point.py, Edge.py, Shape.py)
                │
                ▼
[Real-Time Canvas Animation] ────────► (animation.py -> Graphical Canvas)
