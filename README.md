# HSM200-Office-Rebuild
HOmeSeer 200 Sensor with ha and smartthings hub
**cat <<'EOF' > README.md
# 🏠 HSM200 Office Rebuild (Einstein NAS)

This repository contains a **complete rebuild package** for the **HomeSeer HSM200 Office Smart Sensor** and its integration with **Home Assistant (Einstein NAS environment)**.  
It includes all automations, Z-Wave device mappings, and scripts required to restore or clone the setup.

---

## 📁 Project StructureHSM200-Office-Rebuild/
├── config/
│   ├── automations/
│   │   └── hsm200_office.yaml          # Core HSM200 automations (color, motion, fire, etc.)
│   ├── zwave/
│   │   └── device_hsm200_office.json   # Entity/device ID mapping for cloning
│   ├── scripts/
│   │   └── record_office_clip.yaml     # Vivint camera record & notify script
│   ├── dashboards/
│   │   └── vivint_clip_status.yaml     # Dashboard sensor & card definitions
│   └── config.yaml                     # Base Home Assistant configuration
├── .gitignore
└── README.md


---

## ⚙️ Features
- **Smart Lighting Automations**  
  - Motion → Yellow (5s)  
  - Normal Temp → Green  
  - Fire/CO → Red (5m)  
  - Cloudy/Evening → Blue  

- **Vivint Office Camera Integration**  
  - 120-second automatic recordings  
  - Manual trigger via Dashboard or Automation  
  - Saved under `/media/VivintClips` with 10-day retention  
  - Optional “DoNotDelete” folder for long-term clips  

- **Alexa Shopping List Sync**  
  - Two-way Flask bridge for Alexa ↔ Home Assistant list management  

---

## 🧱 Installation Steps

1. **Clone or copy** this repository:
   ```bash
   git clone git@github.com:mjc8278a/HSM200-Office-Rebuild.git
   cd HSM200-Office-Rebuild
   
   ---

   ## ⚙️ Features
   - **Smart Lighting Automations**  
     - Motion → Yellow (5s)  
     - Normal Temp → Green  
     - Fire/CO → Red (5m)  
     - Cloudy/Evening → Blue  

   - **Vivint Office Camera Integration**  
     - 120-second automatic recordings  
     - Manual trigger via Dashboard or Automation  
     - Saved under `/media/VivintClips` with 10-day retention  
     - Optional “DoNotDelete” folder for long-term clips  

   - **Alexa Shopping List Sync**  
     - Two-way Flask bridge for Alexa ↔ Home Assistant list management  

   ---

   ## 🧱 Installation Steps

   1. **Clone or copy** this repository:
      ```bash
      git clone git@github.com:mjc8278a/HSM200-Office-Rebuild.git
      cd HSM200-Office-Rebuild
	  
	  cp -r config/* /volume1/docker/apps/home_assistant/config/
	  
	  
	  ---

	  ### ✅ After you run that:
	  Then commit and push the new `README.md`:

	  ```bash
	  git add README.md
	  git commit -m "Rebuilt README with full documentation"
	  git push origin main
	  cp -r config/* /volume1/docker/apps/home_assistant/config/*
