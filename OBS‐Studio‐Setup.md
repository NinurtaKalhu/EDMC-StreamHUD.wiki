# OBS Studio Setup

The plugin generates a lightweight `HUD.html` file that automatically refreshes itself every second. 

**Adding the Overlay to OBS:**
1. Open OBS Studio and select the Scene where you want the HUD.
2. In the **Sources** panel, click the `+` icon and select **Browser**.
3. Name the source something like `EDMC HUD` and click **OK**.
4. Check the **Local file** box.
5. Click **Browse** and navigate to `Documents\EDMC-StreamHUD\HUD.html`.
6. Set the **Width** and **Height** depending on your layout (e.g., `800`x`400` for vertical, `1920`x`100` for horizontal ticker).
7. Delete any default code in the **Custom CSS** field to ensure the plugin's styling applies correctly.
8. Click **OK**.

You can now drag and resize the Browser source around your OBS canvas. The overlay updates in real-time as long as EDMC is running alongside your game.