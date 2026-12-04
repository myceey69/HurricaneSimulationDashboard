# AEGIS (Adaptive Emergency Ground Integration System)

AEGIS is a prototype dashboard for hurricane rescue, built in 14 hours at the Gemini Hackathon at UCLA (March 2026). It plays out a simulated flood rescue in downtown Houston: a map of flood zones, hazards, and people to reach; a replay of one robot's route with its telemetry; and a design loop in which the dashboard flags where standard rescue equipment will fail, Gemini renders a robot built for that terrain, and Veo animates the robot's deployment.

The map, robots, and telemetry are simulated, and the gap analysis is scripted. The image generation, video generation, voice assistant, and music are live calls to Google's models. See [What is simulated](#what-is-simulated).

## Design

![AEGIS workflow](workflow.png)

The full system we designed takes hazard data layers (HURREVAC, SLOSH, FEMA RAPT) and unstructured field reports, and uses Gemini to type resources, analyze terrain, and identify gaps in equipment, with a plain-language justification for the emergency operations center's ops chief. Gemini's image model ("Nano Banana") renders a robot specified for each gap, Veo simulates its deployment, and the result is packed into a pre-cached mission playbook of about 40 MB for responders in the field. The prototype builds the image and video steps of this pipeline on simulated inputs.

## Using the dashboard

1. **Watch the mission.** Press play on the Mission Timeline to replay RBT-Alpha's route: 80 steps, each 5 seconds of mission time, at 1×, 2×, 5×, or 10×. The Live Telemetry panel shows the robot's signal strength and the water depth as it moves. Map layers can be toggled: Tactical Routes, Hazard Analysis (debris, deep water, power lines, collapse), Terrain Saturation (shallow and severe flood zones), and Resource Gaps (stranded people and a supply drop).
2. **Pool Resources.** Confirms that assets from USAR TF1, a WHO drone team, and FEMA are synced. This step is simulated; no outside data is pulled.
3. **Identify Gap.** Runs a scripted gap analysis that picks one of three scenarios, vetoes the standard equipment, and recommends a specialized robot, shown with its chassis, gait, and payload:
   - 98% soil saturation, where existing wheeled robots will fail: **Mud-Runner Hexapod**
   - Floodwater moving faster than 5 m/s, where standard rescue boats snag on debris: **Urban-Skimmer Fan-Bot**
   - Total soil liquefaction, where tracked robots are too heavy: **Aero-Lift Cargo Drone**
4. **Generative Genesis.** Click "Generate [robot] Spec" to send the recommended robot's name, chassis, and gait to Gemini's image model, which renders the robot working through mud and urban debris in a hurricane. "Export Technical Brief" downloads the rendering as a PNG. Without a gap analysis, it renders the Mud-Runner Hexapod.
5. **Deployment Simulation.** Click "Animate Nano Design" to send the rendering to Veo 3.1, which makes a short 1080p video of the robot moving through disaster terrain. Generation takes 2–3 minutes. With no rendering yet, "Generate Simulation" makes the video from a text description alone.

## Voice assistant and music

- **JARVIS** (Chrome or Edge; turn on with `VITE_ENABLE_VOICE=true`, see Setup): say "Jarvis" followed by a command, such as "show flood zones", "hide hazards", "select robot alpha", "play", "pause", "restart", "speed up", "slow down", "status report", or "help". Anything else goes to Gemini along with the current mission state, and a short answer is read aloud.
- **Mission Ambience:** click "Mission Ambience" to stream music generated live by Lyria RealTime. The music follows the mission (calm while planning, active during the replay, triumphant when the replay ends), or you can pick one of five themes by hand.

## Technology

- **React 19** and **Vite 8**
- **Leaflet** (React Leaflet) with OpenStreetMap tiles for the tactical map
- **Google Gen AI SDK** (`@google/genai`):
  - Gemini image generation (`gemini-3.1-flash-image-preview`) for robot renderings
  - Veo 3.1 (`veo-3.1-fast-generate-preview`) for deployment videos
  - Gemini (`gemini-2.0-flash-exp`) for answering voice questions
  - Lyria RealTime (`lyria-realtime-exp`) for mission music
- **Web Speech API** for speech recognition and spoken replies
- **Lucide React** for icons

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create a `.env` file in the root directory:
   ```
   VITE_GOOGLE_GENAI_API_KEY=your_gemini_api_key_here
   VITE_ENABLE_VOICE=true
   ```
   The second line is optional and turns on the JARVIS voice assistant. To use a wake word other than "Jarvis", add `VITE_JARVIS_WAKE_WORD=yourword`.

3. Start the dashboard and open the local address Vite prints:
   ```bash
   npm run dev
   ```

The image, video, voice, and music features call preview and experimental Google models, so the API key needs access to them, and the model names may change. Vite builds the API key into the browser code, so run AEGIS locally and do not deploy it with a real key.

## What is simulated

- The map, robot positions, battery levels, and telemetry are mock data for downtown Houston (`src/data/mockData.js`). No live data feeds (HURREVAC, SLOSH, FEMA) are connected.
- Pool Resources and Identify Gap are scripted. The Gemini terrain analysis in the design diagram is not built yet.
- "Export to Playbook", "Deploy Sensor Array", and "Override Manual Link" are placeholders.
- By voice, robot selection works for RBT-Alpha only, and "identify gaps", "pool resources", "generate robot", and "generate video" reply aloud without running the step.

---
*AEGIS: Turning a 40GB map of everything into a 40MB playbook of what matters.*
