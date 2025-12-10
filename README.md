# **Saving Fin — AR Climate Resilience Mini-Game**  
*Part of the Santa Cruz Riverwalk Climate Resilience Games*

Saving Fin is an AR-powered climate-resilience mini-game designed to educate the Santa Cruz community about flooding, river ecosystems, and local volunteering opportunities. Built for the Santa Cruz Riverwalk, players learn through a playful interaction with steelhead trout, river redds, and real mosaics along the trail.

This is one of two currently active AR mini-games developed for the Riverwalk climate resilience experience.

---

## 🎯 **Project Purpose**
Saving Fin aims to promote **climate resilience**, specifically **flooding awareness**, using a localized, community-centered, and interactive AR experience. By blending storytelling, environmental science, and augmented reality, the game encourages players to learn about river conditions and discover ways to support local watershed health.

---

## 🌊 **Inspiration**

### **Current Concept: Restoring Steelhead Trout Redds**
Steelhead trout lay their eggs in gravel nests, or “redds.” These can be damaged or washed out when river water levels rise. Saving Fin simulates this ecological challenge in AR, asking players to:

- Locate Fin the steelhead trout using real mosaic art through AR image tracking  
- Learn about flooding risks along the San Lorenzo River  
- Rebuild endangered redds by dragging and placing small/large rock pieces  
- Use spatial AR mechanics to restore the redds before time runs out  

### **Original Concept**
Previous versions incorporated ideas from *Instream River Training* research and tied gameplay to micro-grain riverbed puzzles inspired by the Mosaic Riverwalk Wall.

---

## 🌱 **Community Connection**
Saving Fin integrates **local volunteer opportunities** from the Coastal Watershed Council. Completing the game awards badges and guides players toward real community stewardship opportunities along the river.

---

# 🛠️ **Tools & Technologies**

**Core Technologies**
- Unity (AR Foundation + XR Interaction Toolkit)  
- Unity C# scripts for AR mechanics, drag interactions, state management, and UI  
- Luma AI Genie — AI-generated 3D rock pieces  
- Custom animated steelhead trout (Fin Steelsel)

**Research & References**
- Coastal Watershed Council: steelhead trout ecology  
- Mosaic Riverwalk Wall — Kathleen Crocetti  
- Instream River Training (Werdenberg et al.)  
- CCCR AR Riverwalk resources  
- Draw.io flowcharts, wave animation prototypes  
- AR Image Detection tutorials (lightsandclockwork, Alive Studios)

---

# 🎮 **Gameplay Breakdown**

Saving Fin's full gameplay loop exists in the **SavingFin** scene inside the Unity project.

### **1. Rosa’s Intro Dialogue**
Rosa introduces the situation (rising river levels endangering trout redds) and prompts the player to locate Fin.

### **2. Mosaic Scanning**
Players see:
- A pop-up with mosaic info  
- An optional artist info button  
- A “Start” button to begin scanning  

Players match an AR scanning circle to the real mosaic, triggering the appearance of a 3D animated Fin Steelsel.

### **3. Fin Dialogue**
Tapping Fin begins story dialogue explaining the flooding issue and the player’s mission.

### **4. River Puzzle (Main Game)**
- Guided tutorial on first playthrough  
- AR riverbed simulation aligns with real-world river orientation  
- Tap-and-drag mechanic for placing stones  
- Correct stone size (small/large) determines “satisfaction” of each redd  
- 3 total levels  
- 45 seconds each  

### **5. Win / Lose System**
**Lose:** Retry or exit  
**Win:**  
- Earn a badge  
- Access local volunteer sign-up information  
- Earn a second badge for signing up  

---

# 📂 **Project Structure**

Scripts located in:  
`Assets > Andrea’s Assets > Scripts`

### **Dialogue & Info**
Handles character dialogues and info pop-ups.

### **Effects**
Controls UI blinking, object pulses, scanning circles, and glow effects.

### **Game Scripts**
- **ISnapTargetObserver** – Observes and resets snap targets  
- **SF_ImageTracker** – AR image tracking for mosaics  
- **SF_SnapTarget** – Snap logic, resetting, size-based satisfaction  
- **SF_TapAndDrag** – AR drag mechanic over the Ground layer  
- **SF_Timer** – Timer UI, set/pause/reset

### **Managers**
- **SF_ARPlacementManager** – Anchors puzzle container in AR space  
- **SF_GameManager** – Level progression, completion logic, timers  
- **SF_LevelTransitionManager** – Smooth transitions with coroutines  
- **SF_Menu** – Return-to-map (WIP)  
- **SF_TutorialManager** – Tutorial flow, instruction display, interaction tracking  
- **SF_UIManager** – Activates/deactivates all UI elements  
- **SF_Undo** – Undo stack per level for both tutorial and gameplay

### **Old Scripts**
Archived; no longer in use.

---

# 🧩 **Previous System Layout (Legacy)**
Older versions were separated into individual Unity scenes:
- Start Scene  
- Scanning Fin  
- Riverbank Puzzle  
- Lose Scene  
- Win Scene  

The current version consolidates all components into a single scene.

---

# 🐛 **Challenges & Limitations**

### **Unity AR Foundation**
- **TrackedImageManager** cannot re-enable an image once it’s disabled or destroyed  
  - Affects restarts & multi-minigame support  
- **Plane Detection** also cannot be re-initialized after reset  

Future patches may require custom tracking/plane solutions.

---

# 🚧 **Future Directions**
Plans for a multi-minigame AR ecosystem along the Riverwalk:

- Additional ecological mini-games (e.g., removing invasive plants)  
- More achievements and badges  
- Expanded volunteer integrations  
- Location-based unlocks  
- Extended storytelling across more species and habitats  

Long-term vision:  
An educational AR trail that mirrors real-world climate resilience work.

---

# 📜 **License**
Add license information here.

---

# 🤝 **Acknowledgments**
- Coastal Watershed Council  
- Kathleen Crocetti  
- Santa Cruz Riverwalk Community Partners  
- UCSC CCCR AR Riverwalk Team  
