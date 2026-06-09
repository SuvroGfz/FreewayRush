# FreewayRush 🏎️⚡

**FreewayRush** is an adrenaline-fueled, endless driving and reflex game built using the **Unity Game Engine**. Take control of your vehicle on a chaotic, multi-lane highway, dodge unpredictable traffic, avoid devastating collisions, and put your split-second decision-making to the test!

---

## 📸 Media & Previews

Here is a look at the game's high-speed action and slick visual menus:

### Main Menu Interface
*(Using the custom-designed background menu textures from the project)*
![Main Menu Background](./Assets/Textures/MenuBackground.png)

### Active Gameplay
*(Fast-paced lane dodging with low-poly custom vehicles)*
![Active Gameplay](./Assets/Textures/GameplayPreview.png)

> **Note:** If your images are located in a different directory or named differently, you can easily update the relative image paths (e.g., `./Assets/...`) in this README to match your exact repository paths.

---

## 🎮 Key Features

* **Dynamic Endless Spawning:** Smart traffic spawner systems that scale in difficulty, speed, and congestion the longer you survive.
* **Responsive Steering & Physics:** Fluid C# control mechanics optimized for immediate, tactile player responses and sharp maneuvers.
* **Low-Poly Arcade Aesthetics:** Sleek 3D vehicle assets modeled specifically for optimized performance and a clean, modern retro-arcade look.
* **Sleek HUD & Menu Design:** Intuitively laid out interface components including real-time score counters, multipliers, and highly interactive menu panels.

---

## 🛠️ Technology Stack & Tools

FreewayRush represents a complete pipeline integrating industry-standard game development tools:

| Component | Technology / Tool Used | Description |
| :--- | :--- | :--- |
| **Game Engine** | [Unity Engine](https://unity.com/) | Handles core physics, multi-lane coordinate grids, collision detection, and scene transitions. |
| **Programming** | C# (C-Sharp) | Controls traffic AI state machines, score multipliers, player mechanics, and particle system triggers. |
| **3D Modeling** | [Blender](https://www.blender.org/) | Custom modeling, optimization, and export of 3D low-poly vehicle assets and road configurations. |
| **UI & Texturing** | [Adobe Photoshop](https://www.adobe.com/products/photoshop.html) | Crafting HUD UI assets, button graphics, custom fonts, and atmospheric background overlays. |

---

## 🚀 Installation & Local Setup

Want to run, test, or modify FreewayRush locally? Follow these steps:

### Prerequisites

* **Unity Hub & Unity Editor:** Version `2021.3 LTS` or higher is highly recommended.
* **IDE:** Visual Studio or VS Code configured with the *Game Development with Unity* workload.

### Step-by-Step Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/SuvroGfz/FreewayRush.git](https://github.com/SuvroGfz/FreewayRush.git)
   ```

2. **Import into Unity:**
   * Open **Unity Hub**.
   * Click **Add** -> **Add project from disk**.
   * Select the root folder of the cloned `FreewayRush` repository.
   * Select your target editor version and open.

3. **Run the Game:**
   * Go to the `Assets/Scenes` directory in the Project window.
   * Open the main menu scene (`Menu.unity` or `MainMenu.unity`).
   * Press the **Play** button at the top center of the editor!

---

## 📂 Project Directory Structure

```text
Assets/
 ├── Animations/      # Custom animations for UI elements, vehicle movements, and effects
 ├── Materials/       # Visual materials and shader setups for vehicles and environments
 ├── Models/          # Custom low-poly vehicle and highway 3D models (.fbx) from Blender
 ├── Prefabs/         # Reusable game objects (player vehicle, traffic cars, obstacles)
 ├── Scenes/          # Main Menu, active Endless Gameplay, and Game Over scenes
 ├── Scripts/         # C# Scripts managing Player Controls, AI Traffic, Spawning, and UI
 └── Textures/        # Custom-made UI sprites, menu screens, and background overlays (Photoshop)
```

---

## 🤝 Contributing

Contributions are always welcome! If you have ideas for new vehicle types, obstacle patterns, power-ups, or performance optimizations:

1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.
