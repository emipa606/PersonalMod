# GitHub Copilot Instructions for RimWorld Modding - ??? personal MOD (Continued)

## Mod Overview and Purpose
The "??? personal MOD (Continued)" is an update and continuation of the "斯坦石s" mod for RimWorld. This mod introduces various fun and interesting equipment designed for entertainment purposes. The mod includes super cheat buildings and weapons that provide significant advantages, such as zero power consumption turrets, high shield belts, and high durability doors and walls. The mod has been adapted to work with the A18 version of RimWorld.

## Key Features and Systems
1. **3GUN.2RPG, Unbalanced**: A unique weapon setup designed for overpowered gameplay.
2. **Zero Power Consumption Turrets**: Turrets that do not consume any power, allowing for unlimited use.
3. **High Shield Belt**: Provides extremely high shields, allowing the player to have a gun at the same time.
4. **High Durability Doors and Walls**: Doors and walls with significantly higher hit points than standard.
5. **Zero Electricity Solar Lamp**: Consumes no electricity and can cool the surrounding space to a minimum of 21 degrees Celsius.
6. **Stellar Power Station**: Comes in two sizes (1x1 and 3x3), providing substantial power output.
7. **Huge Capacity Battery**: Offers a large power storage capacity with full resistance armor.
8. **Low-Key Inner Lining**: Makes the player invulnerable and helps avoid natural temperature effects.
9. **Melee Weapon "镜面杀戮"**: A highly destructive melee weapon.
10. **New Fabrics and Metals**: Introduces new materials for crafting.

## Coding Patterns and Conventions
- **C# Files**: The mod uses C# for creating custom components and gizmos. The code follows standard RimWorld modding conventions.
- **XML Integration**: The mod uses XML files to define new things, such as buildings, apparel, and weapons. XML files are organized into directories based on the type of definitions they contain.
- **Harmony Patching**: The mod uses Harmony for patching existing RimWorld code to add or modify functionality. Patches are applied to fix bugs and enhance existing features.

## XML Integration
The mod includes several XML files for defining new things in the game:

- **Z_Building_power.xml**: Defines power-related buildings.
- **Z_Building_Zhaos.xml**: Defines specific buildings and weapons.
- **Z_Buildings_Temperature.xml**: Defines temperature-related buildings.
- **Z_Buildings_Tower.xml**: Defines turrets and tower-related buildings.
- **Apparel_Zhaos.xml**: Defines new apparel items.

## Harmony Patching
The mod uses Harmony to patch existing RimWorld code. The following patches are included:

- **Gizmo_Vanya_EnergyShieldStatus.cs**: Adds a gizmo to display the energy shield status.
- **Vanya_ShieldBelt.cs**: Manages the shield belt's energy and damage absorption.

## Suggestions for Copilot
When working with the "??? personal MOD (Continued)" mod, GitHub Copilot can be used to assist with the following tasks:

1. **XML Defs Creation**: Copilot can help create new XML definitions for buildings, weapons, and apparel.
2. **C# Component Development**: Copilot can assist in writing custom C# components, such as new gizmos or custom apparel.
3. **Harmony Patching**: Copilot can help generate Harmony patches for modifying existing RimWorld code.
4. **Bug Fixing**: Copilot can assist in identifying and fixing bugs within the mod's code and XML files.
5. **Documentation**: Copilot can help generate documentation for the mod, including comments and README files.

### Example Copilot Commands
- **Create a new XML def for a building**:
  xml
  <ThingDef>
    <label>High Durability Door</label>
    <defName>HighDurabilityDoor</defName>
    <description>A door with extremely high hit points.</description>
    <statBases>
      <MaxHitPoints>200</MaxHitPoints>
    </statBases>
    <thingClass>Building_Door</thingClass>
  </ThingDef>
  

- **Generate a new C# component for a gizmo**:
  csharp
  using Verse;
  using RimWorld;

  public class Gizmo_Vanya_EnergyShieldStatus : Gizmo
  {
    public override float GetWidth(float maxWidth)
    {
      return 20f;
    }

    public override void GizmoOnGUI(float maxWidth, GizmoRenderParms parms)
    {
      GUI.Label(new Rect(0, 0, maxWidth, 20), "Energy Shield: Full");
    }
  }
  

- **Create a Harmony patch to fix a bug**:
  csharp
  using HarmonyLib;
  using Verse;

  [HarmonyPatch(typeof(Turret), "FireAt")]
  public static class Turret_FireAt_Patch
  {
    public static void Prefix(Turret __instance, TargetInfo targ)
    {
      if (__instance != null && targ != null)
      {
        // Custom logic to fix the bug
      }
    }
  }
  

## Contributing to the Mod
To contribute to the "??? personal MOD (Continued)" mod, follow these guidelines:

1. **Fork the Repository**: Fork the mod's repository on GitHub.
2. **Clone the Repository**: Clone the forked repository to your local machine.
3. **Create a New Branch**: Create a new branch for your changes.
4. **Make Changes**: Make the necessary changes to the mod's code and XML files.
5. **Commit Changes**: Commit your changes with a descriptive commit message.
6. **Push Changes**: Push your changes to your forked repository.
7. **Create a Pull Request**: Create a pull request to the original repository with your changes.
8. **Follow Coding Conventions**: Ensure that your code follows the mod's coding conventions.

By following these guidelines, you can contribute to the development of the "??? personal MOD (Continued)" mod and help make it even better!

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

