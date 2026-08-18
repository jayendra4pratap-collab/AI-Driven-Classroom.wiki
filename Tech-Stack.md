# Tech Stack

## Frontend
| Technology | Purpose |
|---|---|
| **React** (via CDN + Babel standalone) | Component-based UI |
| **HTML5 / CSS3** | Structure and styling |
| **Web Speech API** | Browser-native speech-to-text for live voice listening |
| **Fetch API** | Communicating with the backend |

## Backend
| Technology | Purpose |
|---|---|
| **Node.js** | JavaScript runtime for the server |
| **Express.js** | Routing and middleware |
| **Multer** | Handling PDF file uploads |
| **pdf-parse** | Extracting text content from uploaded PDFs |
| **bcryptjs** | Password hashing |
| **jsonwebtoken (JWT)** | Authentication tokens |

## AI Layer
| Technology | Purpose |
|---|---|
| **OpenAI GPT (gpt-4o-mini)** | Topic analysis, summary generation, grounded Q&A, quiz generation |
| **OpenAI Embeddings (text-embedding-3-small)** | Semantic similarity matching between live speech and PDF content |
| **Heuristic fallback engine** | Keyword-frequency based topic detection when no API key is set — app remains fully functional without any paid API |

## External Visual Resources
| Source | Used For |
|---|---|
| **PhET Interactive Simulations** | Embeddable science/physics simulations |
| **Sketchfab** | 3D model search links |
| **YouTube** | Animation/explainer video search links |

## Data Storage
| Technology | Purpose |
|---|---|
| **JSON file-based DB** (`db.json`) | Lightweight storage for users, classrooms, materials, sessions, posts, chat logs |

> 🔄 Designed to be easily swapped for **MongoDB** in a production deployment — the data access layer is isolated in `backend/utils/db.js`.

## Why These Choices?

- **No build step required** — React runs directly in-browser via Babel standalone, so the whole app is a single `node server.js` away from running, ideal for rapid prototyping and hackathons.
- **Works with or without an API key** — heuristic fallback ensures the app is always demoable.
- **Free visual resources** — no paid 3D/animation APIs required to get a working experience.