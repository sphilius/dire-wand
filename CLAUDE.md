# CLAUDE.md - AI Assistant Guide for The Dire Wand

**Purpose:** This document provides comprehensive guidance for AI assistants (like Claude) working with The Dire Wand codebase. It explains the project structure, development workflows, coding conventions, and key patterns to follow when helping with development, debugging, or creating new features.

**Last Updated:** 2025-11-19
**Codebase Version:** 4.3.0

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Codebase Structure](#2-codebase-structure)
3. [Development Environment](#3-development-environment)
4. [Key Architectural Patterns](#4-key-architectural-patterns)
5. [Coding Conventions](#5-coding-conventions)
6. [Common Tasks & Workflows](#6-common-tasks--workflows)
7. [Important Files Deep Dive](#7-important-files-deep-dive)
8. [Dependencies & External APIs](#8-dependencies--external-apis)
9. [Testing & Debugging](#9-testing--debugging)
10. [Common Pitfalls & Solutions](#10-common-pitfalls--solutions)
11. [When Helping Users](#11-when-helping-users)

---

## 1. Project Overview

### What This Project Is
- **Type:** VR game modification (mod) for Blade & Sorcery
- **Language:** C# (.NET Framework 4.7.2)
- **Build System:** MSBuild (Visual Studio project)
- **Output:** DLL plugin (WandModule.dll) loaded by game engine
- **Target Platform:** Windows PC VR (Oculus/SteamVR)

### Core Purpose
Implements a gesture-based spell casting system with:
- 30 unique magical spells organized into progression tiers
- VR hand gesture recognition and tracking
- Physics-based object manipulation
- Tutorial/progression system with save/load
- Extensible architecture for community-created spells

### Key Design Philosophy
**"Moddable by Intent"** - The entire architecture is designed to make it easy for community members to create custom spells. This informs every architectural decision:
- Simple base class (`WandModule`) with clear override points
- Fluent API for gesture sequences (readable, chainable)
- Extensive utility library to avoid repetitive boilerplate
- 30 example spells serving as templates

---

## 2. Codebase Structure

### File Organization

```
dire-wand/
├── Core Infrastructure (8 files, ~4,323 LOC)
│   ├── ItemModuleWand.cs      [1,184 LOC] Main orchestrator, wand behavior
│   ├── Gesture.cs             [  844 LOC] VR gesture recognition engine
│   ├── Utils.cs               [2,160 LOC] Massive utility library (100+ methods)
│   ├── SequenceTracker.cs     [  379 LOC] State machine for gesture sequences
│   ├── StateTracker.cs        [  180 LOC] State change notification system
│   ├── Tutorial.cs            [  484 LOC] Progression & save system
│   ├── PID.cs                 [   92 LOC] Physics PID controllers
│   └── WandModule.cs          [   54 LOC] Base class for all spells
│
├── Modules/ (30 spell files, ~2,549 LOC)
│   ├── Basic.cs               [   77 LOC] Simple energy blast (STUDY THIS FIRST)
│   ├── Fireball.cs            [   60 LOC] Projectile spell pattern
│   ├── Lift.cs                [  113 LOC] Continuous manipulation spell
│   ├── Lightning.cs           [   89 LOC] Lightning bolt with trail
│   ├── Force.cs               [   74 LOC] Dual-hand gesture example
│   ├── Scale.cs               [  395 LOC] Most complex spell
│   └── ... (24 more spells)
│
├── Configuration
│   ├── Wand.csproj            Build configuration & dependencies
│   ├── Wand.sln               Visual Studio solution
│   └── Properties/AssemblyInfo.cs
│
└── Documentation
    ├── README.md              Minimal project description
    ├── LICENSE                GPL v3 license
    ├── UPDATES.md             Status report (this analysis)
    └── CLAUDE.md              This file
```

### Namespace Organization

```csharp
namespace Wand;                  // Main spell implementations, wand behavior
namespace ExtensionMethods;      // Utility extensions (in Utils.cs)
namespace GestureEngine;         // Gesture recognition (in Gesture.cs)
namespace SequenceTracker;       // State machine framework
```

**Convention:** All spell modules use `namespace Wand;` and inherit from `WandModule`.

---

## 3. Development Environment

### Required Software
1. **Visual Studio 2019+** or **JetBrains Rider**
2. **.NET Framework 4.7.2 SDK**
3. **Blade & Sorcery** (installed via Steam/Oculus)
4. **Git** (for version control)

### Build Configuration

**IMPORTANT BUILD PORTABILITY ISSUE:**
The .csproj contains hard-coded absolute paths to game installation:

```xml
<Reference Include="ThunderRoad">
    <HintPath>D:\Games\Oculus\Software\Software\warpfrog-blade-sorcery\BladeAndSorcery_Data\Managed\ThunderRoad.dll</HintPath>
</Reference>
```

**When helping users with build issues:**
- These paths are specific to the original developer's machine
- Users must modify paths in Wand.csproj to match their installation
- Recommend using environment variables for portability
- Post-build events also have hard-coded paths

### Build Commands
```bash
# Debug build (with symbols, no optimization)
msbuild Wand.sln /p:Configuration=Debug

# Release build (optimized, no debug symbols)
msbuild Wand.sln /p:Configuration=Release
```

**Output Location:** `bin/Debug/WandModule.dll` or `bin/Release/WandModule.dll`

### Post-Build Process
The .csproj includes post-build events that copy DLL to:
1. SDK build staging area: `E:\BasSDK\BuildStaging\Catalogs\Wand\`
2. Game mod folder: `D:\Games\Oculus\Software\...\StreamingAssets\Mods\Wand\`

**These will fail on other machines** - this is expected and can be ignored during development.

---

## 4. Key Architectural Patterns

### Pattern 1: Spell Module Inheritance

**Every spell follows this pattern:**

```csharp
using ExtensionMethods;
using ThunderRoad;
using UnityEngine;

namespace Wand;

public class MySpell : WandModule {
    // Private fields for effects, data, state
    private EffectData effectData;
    private Gradient gradient;

    // OnInit: Called once when spell is registered
    public override void OnInit() {
        base.OnInit();

        // Load effect data from game catalog
        effectData = Catalog.GetData<EffectData>("EffectName");

        // Configure gradients/colors
        gradient = Utils.FadeInOutGradient(Color.red, Color.yellow);

        // Define gesture sequence using fluent API
        wand.button.Then(() => condition)
            .Do(CastSpell, "Spell Name");
    }

    // OnUpdate: Called every frame while wand is held (optional)
    public override void OnUpdate() {
        // Continuous effects, state checks
    }

    // OnReset: Called when gesture sequence resets (optional)
    public override void OnReset() {
        // Cleanup, reset state
    }

    // Spell implementation
    public void CastSpell() {
        MarkCasted(); // IMPORTANT: Track for tutorial progression
        // Actual spell effect here
    }
}
```

**Critical Methods:**
- `OnInit()`: Setup, load assets, define gestures (MUST call `base.OnInit()`)
- `OnUpdate()`: Per-frame logic (continuous spells)
- `OnReset()`: Cleanup when gesture fails/resets
- `MarkCasted()`: **ALWAYS call when spell successfully casts** (tutorial tracking)

### Pattern 2: Gesture Sequence Definition

Uses fluent API from SequenceTracker.cs:

```csharp
// Simple: Button press → Action
wand.button.Do(Fire, "Fire");

// Conditional: Button → Check condition → Action
wand.button.Then(() => wand.tipVelocity.magnitude > 5)
    .Do(Fire, "Fast Fire");

// Multi-step: Button → Swirl → Multiple casts
var step = wand.button.Then(wand.Swirl(SwirlDirection.Clockwise));
for (var i = 0; i < 3; i++) {
    step = step.Then(wand.Brandish()).Do(Fire, "Fire");
}

// Dual-hand gesture
wand.button.With(wand.otherHand.button)
    .Then(() => hands are in correct position)
    .Do(DualHandSpell, "Force Push");
```

**Available Gesture Helpers** (defined in ItemModuleWand.cs):
- `wand.Swirl(direction)` - Circular motion detection
- `wand.Brandish()` - Quick forward thrust
- `wand.Flick()` - Flick gesture
- `wand.button` - Trigger button state tracker
- `wand.otherHand.button` - Other hand's button

**Key Concept:** Gesture sequences are state machines built with method chaining.

### Pattern 3: Effect Spawning

```csharp
// Load effect data (in OnInit)
var effectData = Catalog.GetData<EffectData>("WandBasicCast");

// Spawn effect at runtime
var effect = effectData.Spawn(wand.transform);
effect.SetMainGradient(gradient);      // Set color
effect.SetSource(wand.tip);            // Start position
effect.SetTarget(target.Transform);    // End position (optional)
effect.Play();                         // Start playing
```

**Common Effect Names:**
- `WandBasicCast` - Generic spell cast effect
- `WandBasicHit` - Generic hit effect
- `SpellFireball` - Fireball effect
- See other spells for more examples

### Pattern 4: Target Acquisition

```csharp
// Get target entity (creature or item)
var direction = wand.tip.forward * 20; // Search direction
var target = wand.GetTargetEntity(
    direction,
    preferLive: true,      // Prefer living creatures
    preferCreature: true   // Prefer creatures over items
);

if (target == null) return; // No valid target

// Use target
var position = target.WorldCenter;
var rigidbody = target.Rigidbody();
var creature = target.creature as Creature;
```

**Target Types:**
- `creature` - NPCs and player
- `item` - Physics objects in the world
- Both implement common interface with `Transform`, `Rigidbody()`, `WorldCenter`

### Pattern 5: Damage Application

```csharp
if (target.creature is Creature creature && !creature.isKilled) {
    creature.Damage(new CollisionInstance(
        new DamageStruct(DamageType.Energy, damageAmount) {
            hitRagdollPart = creature.ragdoll.rootPart,
            pushLevel = 1 // Push strength (0-3)
        }
    ) {
        casterHand = wand.item.mainHandler.caster,
        contactPoint = creature.ragdoll.rootPart.transform.position,
        intensity = 1,
        impactVelocity = direction * force
    });
}
```

**Damage Types:** Energy, Blunt, Slash, Pierce

### Pattern 6: Physics Manipulation

```csharp
// Direct force application
target.Rigidbody().AddForce(direction * strength, ForceMode.VelocityChange);
target.Rigidbody().AddTorque(torque, ForceMode.VelocityChange);

// PID-controlled smooth movement (better for continuous spells)
var pid = new RBPID(target.Rigidbody(), targetPosition);
pid.Update(); // Call every frame in OnUpdate()
```

**Force Modes:**
- `ForceMode.VelocityChange` - Instant velocity (ignores mass)
- `ForceMode.Impulse` - Instant force (respects mass)
- `ForceMode.Force` - Continuous force
- `ForceMode.Acceleration` - Continuous acceleration (ignores mass)

---

## 5. Coding Conventions

### C# Style
- **Namespace:** Always `namespace Wand;` for spell modules
- **Class Names:** PascalCase (e.g., `Fireball`, `SlowZone`)
- **Private Fields:** camelCase (e.g., `effectData`, `gradient`)
- **Methods:** PascalCase (e.g., `Fire()`, `CastSpell()`)
- **Constants:** PascalCase or UPPER_SNAKE_CASE

### Null Safety
Modern C# nullable patterns are used:

```csharp
// Null-coalescing assignment
videoAddresses ??= new List<string>();

// Null-coalescing operator
var result = value ?? defaultValue;

// Null-conditional operator
target?.Transform?.position;
```

### Pattern Matching
```csharp
// Type patterns
if (target.creature is Creature creature) {
    // Use creature
}

// Multiple pattern matching
if (creature.ragdoll.state is Ragdoll.State.Destabilized or Ragdoll.State.Inert) {
    // ...
}
```

### Lambda Expressions
Heavily used for gesture conditions:

```csharp
wand.button.Then(() => wand.tipVelocity.magnitude > 5)
    .Do(() => {
        Fire();
        MarkCasted();
    }, "Fire");
```

### Extension Methods
**Heavily relied upon** - defined in Utils.cs:

```csharp
// Vector extensions
velocity.MostlyZ()                    // Is Z component dominant?
transform.forward.Closest(vectors)    // Find closest vector

// GameObject extensions
item.Haptic(intensity)                // Trigger controller vibration
entity.RunAfter(action, delay)        // Run action after delay

// Rigidbody extensions
target.Rigidbody()                    // Get rigidbody component
```

**When suggesting code:** Assume these extensions are available and prefer them over verbose alternatives.

---

## 6. Common Tasks & Workflows

### Task 1: Creating a New Spell

**Step-by-step process:**

1. **Create new file** in `Modules/` directory (e.g., `MySpell.cs`)

2. **Copy template from Basic.cs:**
```csharp
using ExtensionMethods;
using ThunderRoad;
using UnityEngine;

namespace Wand;

public class MySpell : WandModule {
    private EffectData effectData;

    public override void OnInit() {
        base.OnInit();

        effectData = Catalog.GetData<EffectData>("EffectName");

        wand.button.Then(() => condition)
            .Do(Cast, "MySpell Cast");
    }

    public void Cast() {
        MarkCasted();

        // Spell implementation
        wand.item.Haptic(0.5f);
        effectData.Spawn(wand.tip).Play();
    }
}
```

3. **Add to Wand.csproj:**
```xml
<Compile Include="Modules\MySpell.cs" />
```

4. **Register in game's JSON catalog** (external to this repo - game asset file)

5. **Build and test in VR**

### Task 2: Modifying Existing Spell

1. **Locate spell file** in `Modules/` directory
2. **Understand gesture sequence** defined in `OnInit()`
3. **Modify spell logic** in cast method
4. **Test changes** - requires full VR test
5. **Verify MarkCasted() is still called**

### Task 3: Debugging Gesture Recognition

**Common issues:**
- Gesture not triggering → Check condition in `.Then()`
- Spell fires too easily → Add more strict conditions
- Sequence gets stuck → Verify `.OnReset()` cleans up state

**Debugging tips:**
```csharp
// Add logging (appears in game console)
Debug.Log($"Velocity: {wand.tipVelocity.magnitude}");

// Check state
Debug.Log($"Button: {wand.button.state}");
Debug.Log($"Condition: {condition()}");
```

### Task 4: Adding New Gesture Type

1. **Define helper method** in ItemModuleWand.cs:
```csharp
public Func<bool> MyGesture() {
    return () => {
        // Gesture detection logic
        return wand.tipVelocity.y > 5 && /* other conditions */;
    };
}
```

2. **Use in spell:**
```csharp
wand.button.Then(wand.MyGesture())
    .Do(Cast, "Cast");
```

### Task 5: Spell with Continuous Effect

Use `OnUpdate()` for per-frame logic:

```csharp
private bool isActive;
private float activeTime;

public override void OnInit() {
    base.OnInit();
    wand.button.Hold()
        .Do(() => {
            isActive = true;
            activeTime = Time.time;
            MarkCasted();
        }, "Activate");
}

public override void OnUpdate() {
    if (!isActive) return;

    // Continuous effect each frame
    ApplyContinuousEffect();

    // Stop on button release
    if (!wand.button.state) {
        isActive = false;
    }
}

public override void OnReset() {
    isActive = false;
}
```

---

## 7. Important Files Deep Dive

### ItemModuleWand.cs (45 KB, Core Orchestrator)

**Purpose:** Main entry point, manages wand state and spell registration.

**Key Classes:**
- `ItemModuleWand` - Game integration, loads spell list
- `WandBehaviour` - Per-wand-instance runtime behavior

**Important Fields:**
```csharp
public Transform tip;              // Wand tip position
public Vector3 tipVelocity;        // Tip velocity in world space
public Vector3 localTipVelocity;   // Tip velocity in local space
public Vector3 tipViewVelocity;    // Tip velocity in view space
public StateTracker button;        // Trigger button tracker
public Item item;                  // The wand item
public List<WandModule> spells;    // All registered spells
```

**Important Methods:**
```csharp
public TargetEntity GetTargetEntity(Vector3 direction, bool preferLive, bool preferCreature)
public void PlaySound(SoundType type)
public Func<bool> Swirl(SwirlDirection direction)
public Func<bool> Brandish()
```

**When to modify:** Adding new global wand features, gesture helpers, or changing core behavior.

### WandModule.cs (1.3 KB, Base Class)

**Purpose:** Abstract base class for all spells.

**Key Fields:**
```csharp
public WandBehaviour wand;      // Reference to wand instance
public Item item;               // The wand item
public string title;            // Spell display name
public string description;      // Spell description
public string[] gesture;        // Gesture description for UI
public int tier;                // Tutorial tier (0-4)
public SpellType type;          // Button or Trigger
public Color color;             // Spell color for UI
```

**Key Methods:**
```csharp
public virtual void OnInit()    // Setup, define gestures
public virtual void OnUpdate()  // Per-frame logic
public virtual void OnReset()   // Cleanup on gesture reset
public void MarkCasted()        // MUST call when spell casts
```

**When to modify:** Never - this is the stable API contract.

### SequenceTracker.cs (14 KB, State Machine)

**Purpose:** Fluent API for building gesture sequences.

**Key Concepts:**
- `Step` - A node in the state machine
- Chaining - `.Then()`, `.Do()`, `.With()`, `.Or()`
- Conditions - `Func<bool>` evaluated each frame
- Actions - `Action` executed when conditions met

**Builder Methods:**
```csharp
Step Then(Func<bool> condition, string name = null)
Step Then(Func<bool> start, Func<bool> end, string name = null)
Step Do(Action action, string actionName = null)
Step With(StateTracker other)
Step Or(Func<bool> condition)
Step Delay(float seconds)
Step Repeat()
```

**When to modify:** Adding new sequence building features (rare).

### Utils.cs (82 KB, Utility Library)

**Purpose:** 100+ extension methods for common operations.

**Categories:**
- **Vector/Transform Extensions:** Closest, MostlyZ, SquareDistance, etc.
- **Color/Gradient Utilities:** HexColor, FadeInOutGradient, etc.
- **Physics Helpers:** AddVelocity, SetVelocity, etc.
- **GameObject Extensions:** Haptic, RunAfter, etc.
- **Creature Utilities:** TargetCreature, GetCreatureInCone, etc.
- **Random Utilities:** RandomVector, RandomPointInBounds, etc.

**When helping users:** Reference this file for available utilities - don't reinvent common operations.

**Most useful methods:**
```csharp
Utils.HexColor(r, g, b, intensity)           // Create HDR color
Utils.FadeInOutGradient(color1, color2)      // Create gradient
entity.RunAfter(action, delay)               // Delayed action
transform.forward.Closest(directions)        // Find closest direction
Utils.TargetCreature(pos, dir, range, cone)  // Find creature in cone
```

### Gesture.cs (32 KB, Gesture Recognition)

**Purpose:** VR hand tracking and gesture detection.

**Key Features:**
- Hand position/rotation tracking
- Velocity calculations
- Target detection (raycasts, cone searches)
- Direction analysis

**Important Extension Methods:**
```csharp
Vector3.MostlyX/Y/Z()                    // Dominant axis check
Transform.DirectionTo(target)            // Direction calculation
Player.local.head.HmdMatrix              // VR headset transform
```

**When to modify:** Adding new gesture detection algorithms.

### Tutorial.cs (18 KB, Progression System)

**Purpose:** Tier-based spell unlocking and save/load.

**Key Classes:**
- `TutorialSave` - Save data (which spells cast, current tier)
- `Tutorial` - UI management for tutorial display

**Save Format:** JSON file stored at `wand.sav`

**Important Methods:**
```csharp
TutorialSave.Load()                    // Load or create save
TutorialSave.Save()                    // Persist to disk
TutorialSave.Cast(tier, title)         // Mark spell as cast
TutorialSave.HasCast(title)            // Check if cast before
```

**When to modify:** Changing progression logic or save format.

### PID.cs (3.5 KB, Physics Controllers)

**Purpose:** Smooth physics-based movement.

**Classes:**
- `FloatPID` - Single-axis controller
- `PID` - 3D vector controller
- `RBPID` - Rigidbody-specific controller

**Usage Pattern:**
```csharp
// Create controller
var pid = new RBPID(rigidbody, targetPosition);
pid.SetGains(spring: 100, damping: 10);

// Update each frame
public override void OnUpdate() {
    pid.SetTarget(newTargetPosition);
    pid.Update();
}
```

**When to use:** Lift, Hover, Grapple - any spell needing smooth continuous movement.

---

## 8. Dependencies & External APIs

### ThunderRoad (Game Modding API)

**Critical Classes:**
```csharp
ThunderRoad.ItemModule          // Base for game item behaviors
ThunderRoad.Catalog             // Asset loading system
ThunderRoad.EffectData          // Visual/audio effects
ThunderRoad.Item                // Physics items
ThunderRoad.Creature            // NPCs and player
ThunderRoad.Player              // Player-specific data
ThunderRoad.Ragdoll             // Creature physics
```

**Usage Patterns:**
```csharp
// Loading game assets
var data = Catalog.GetData<EffectData>("EffectName");
var item = Catalog.GetData<ItemData>("ItemName");

// Spawning assets asynchronously
itemData.SpawnAsync(item => {
    // Configure spawned item
    item.transform.position = position;
});

// Player access
var playerPosition = Player.local.transform.position;
var playerHead = Player.local.head.transform;
var playerCreature = Player.currentCreature;
```

**Documentation:** Limited - learn by reading other mods and experimentation.

### Unity Engine

**Key Modules Used:**
```csharp
UnityEngine.CoreModule         // GameObject, Transform, Time
UnityEngine.PhysicsModule      // Rigidbody, Collider, ForceMode
UnityEngine.AudioModule        // AudioSource
UnityEngine.VFXModule          // Particle effects
UnityEngine.UI                 // Tutorial UI
UnityEngine.VideoModule        // Tutorial videos
```

**Common Unity Patterns:**
```csharp
// Transform manipulation
transform.SetPositionAndRotation(pos, rot);
transform.forward / .up / .right

// Physics
rigidbody.AddForce(force, mode);
rigidbody.velocity = velocity;
Physics.Raycast(origin, direction, out hit, maxDistance);

// Time
Time.time          // Total game time
Time.deltaTime     // Frame delta time
```

### 0Harmony (Runtime Patching)

**Purpose:** Modify game code at runtime (not used extensively in this mod).

**Pattern:**
```csharp
[HarmonyPatch(typeof(ClassName), "MethodName")]
class Patch {
    static bool Prefix() { /* ... */ }
    static void Postfix() { /* ... */ }
}
```

### Newtonsoft.Json

**Purpose:** JSON serialization for save system.

**Usage:**
```csharp
// Serialize
string json = JsonConvert.SerializeObject(data);

// Deserialize
var data = JsonConvert.DeserializeObject<TutorialSave>(json);
```

---

## 9. Testing & Debugging

### Testing Strategy

**Reality:** No automated tests - all testing is manual in VR.

**Test Process:**
1. Build DLL
2. Copy to game mod folder (post-build event does this)
3. Launch Blade & Sorcery in VR
4. Spawn wand in game
5. Perform gesture to test spell
6. Verify expected behavior

**Challenges:**
- Slow iteration cycle (relaunch game each time)
- Requires VR headset
- Difficult to reproduce edge cases
- No regression testing

### Debugging Techniques

**1. Unity Debug.Log:**
```csharp
Debug.Log($"Spell cast: {title}");
Debug.LogWarning($"No target found");
Debug.LogError($"Exception: {ex.Message}");
```

Logs appear in: `BladeAndSorcery_Data/output_log.txt`

**2. Visual Debugging:**
```csharp
// Draw debug lines in world (if DebugViz mod available)
Debug.DrawRay(origin, direction, Color.red, duration);
Debug.DrawLine(start, end, Color.green, duration);
```

**3. Haptic Feedback:**
```csharp
// Use controller vibration as debug feedback
wand.item.Haptic(1.0f); // Vibrate when reaching code point
```

**4. Color Feedback:**
```csharp
// Change spell color to indicate state
effect.SetMainGradient(isActive ? activeGradient : inactiveGradient);
```

### Common Errors

**Build Errors:**
- **"Could not find ThunderRoad.dll"** → Fix paths in .csproj
- **"Target framework not installed"** → Install .NET Framework 4.7.2 SDK
- **Post-build copy failed** → Expected if paths don't exist, ignore

**Runtime Errors:**
- **NullReferenceException on target** → Add null check before using target
- **Spell not triggering** → Check gesture conditions, add debug logs
- **Effect not visible** → Verify effect name, check gradient/color intensity
- **Crash on cast** → Check for divide-by-zero, invalid physics operations

---

## 10. Common Pitfalls & Solutions

### Pitfall 1: Forgetting to Call MarkCasted()

**Problem:**
```csharp
public void Fire() {
    // Spell logic
    effectData.Spawn(wand.tip).Play();
    // Forgot MarkCasted()!
}
```

**Impact:** Spell doesn't register in tutorial, progression breaks.

**Solution:** **ALWAYS** call `MarkCasted()` when spell successfully executes.

```csharp
public void Fire() {
    MarkCasted(); // First thing!
    effectData.Spawn(wand.tip).Play();
}
```

### Pitfall 2: Not Calling base.OnInit()

**Problem:**
```csharp
public override void OnInit() {
    // Forgot base.OnInit()!
    effectData = Catalog.GetData<EffectData>("Effect");
}
```

**Impact:** Spell color, video addresses, and other base initialization skipped.

**Solution:**
```csharp
public override void OnInit() {
    base.OnInit(); // ALWAYS call base!
    effectData = Catalog.GetData<EffectData>("Effect");
}
```

### Pitfall 3: Null Target Handling

**Problem:**
```csharp
var target = wand.GetTargetEntity(direction);
target.Rigidbody().AddForce(force); // Crash if target is null!
```

**Solution:**
```csharp
var target = wand.GetTargetEntity(direction);
if (target == null) return; // Early exit
target.Rigidbody().AddForce(force); // Safe
```

### Pitfall 4: Force Mode Confusion

**Problem:**
```csharp
// Want instant velocity but used wrong mode
rigidbody.AddForce(velocity, ForceMode.Force); // Continuous, not instant!
```

**Solution:**
```csharp
// Use VelocityChange for instant velocity
rigidbody.AddForce(velocity, ForceMode.VelocityChange);
```

**Quick Reference:**
- Instant velocity → `ForceMode.VelocityChange`
- Instant impulse → `ForceMode.Impulse`
- Continuous → `ForceMode.Force` or `ForceMode.Acceleration`

### Pitfall 5: Async Spawning Timing

**Problem:**
```csharp
itemData.SpawnAsync(item => {
    // This runs LATER, not immediately!
    item.transform.position = position;
});
wand.canRestart = true; // Runs BEFORE spawn completes!
```

**Solution:** Put state changes inside callback if order matters:
```csharp
itemData.SpawnAsync(item => {
    item.transform.position = position;
    wand.canRestart = true; // Now runs after spawn
});
```

### Pitfall 6: Gradient Intensity

**Problem:**
```csharp
// Color too dim to see
var color = new Color(1, 0, 0); // Standard red (not HDR)
```

**Solution:** Use HDR colors via Utils.HexColor:
```csharp
var color = Utils.HexColor(255, 0, 0, 3); // Bright red, intensity 3
```

### Pitfall 7: Creature State Checks

**Problem:**
```csharp
creature.Damage(...); // Damages killed creatures, looks buggy
```

**Solution:** Always check if alive:
```csharp
if (creature.isKilled) return;
creature.Damage(...);
```

### Pitfall 8: Velocity Space Confusion

**Problem:**
```csharp
// Checking world velocity when you want view-relative
if (wand.tipVelocity.z > 5) // World Z, not view Z!
```

**Solution:** Use appropriate velocity space:
```csharp
wand.tipVelocity       // World space
wand.localTipVelocity  // Wand local space
wand.tipViewVelocity   // Player view space (best for gesture detection!)
```

---

## 11. When Helping Users

### Understanding User Intent

**Common requests and how to interpret them:**

1. **"Create a new spell"**
   - Copy Basic.cs or similar spell as template
   - Ask for spell behavior details
   - Determine gesture requirements
   - Choose appropriate effect type (projectile, continuous, instant)

2. **"Fix spell not working"**
   - Check gesture conditions
   - Verify MarkCasted() is called
   - Check for null target issues
   - Review error logs

3. **"Add new gesture"**
   - Define condition in terms of wand velocity/position
   - Create helper method in ItemModuleWand.cs or spell file
   - Test in VR (cannot automate)

4. **"Modify existing spell"**
   - Locate spell file in Modules/
   - Identify change location (OnInit, cast method, OnUpdate)
   - Preserve MarkCasted() call
   - Maintain gesture sequence structure

### Code Suggestions Best Practices

**DO:**
- ✅ Use extension methods from Utils.cs (assume they exist)
- ✅ Follow existing patterns from similar spells
- ✅ Include MarkCasted() in spell casts
- ✅ Add null checks for targets
- ✅ Use HDR colors via Utils.HexColor
- ✅ Call base.OnInit() in overrides
- ✅ Use fluent gesture API consistently
- ✅ Provide complete, compilable code
- ✅ Explain gesture sequence logic
- ✅ Reference line numbers from existing files

**DON'T:**
- ❌ Suggest automated tests (not feasible for VR game mod)
- ❌ Recommend breaking changes to WandModule base class
- ❌ Suggest removing MarkCasted() calls
- ❌ Use placeholder comments like "// TODO: implement"
- ❌ Forget null safety on game engine calls
- ❌ Ignore existing architectural patterns
- ❌ Suggest changes requiring game engine modification

### Explaining Concepts

**When explaining gesture sequences:**
Use concrete examples from existing spells:

```csharp
// Simple: Fireball pattern
wand.button                    // 1. Press trigger
    .Then(wand.Swirl(Clockwise))  // 2. Swirl wand clockwise
    .Then(wand.Brandish())         // 3. Thrust forward
    .Do(Fire, "Fire");             // 4. Cast spell
```

**When explaining spell structure:**
Reference the template pattern (section 4).

**When explaining physics:**
Clarify ForceMode options and when to use each.

**When explaining effects:**
Show complete effect spawn pattern with gradient setup.

### Recommending Spell Examples

**For different spell types, recommend:**

- **Projectile spell** → Fireball.cs (simple, clear pattern)
- **Continuous manipulation** → Lift.cs (OnUpdate pattern, PID usage)
- **Instant effect** → Crush.cs (minimal, quick effect)
- **Dual-hand gesture** → Force.cs (With() pattern)
- **Area effect** → SlowZone.cs (sphere detection)
- **Complex mechanics** → Scale.cs (largest, most features)
- **Basic starting point** → Basic.cs (simplest complete spell)

### Handling Build Issues

**If user reports build failure:**

1. **Check .csproj paths** - Most common issue
   - Paths are hard-coded to original developer's machine
   - User must edit to match their installation
   - Suggest environment variables for portability

2. **Check .NET Framework version**
   - Must have 4.7.2 SDK installed
   - Visual Studio should include this

3. **Post-build errors are expected**
   - Copy commands fail if paths don't exist
   - Can be ignored during development
   - Only matter for deployment to game

4. **Missing references**
   - All dependencies must be in game installation
   - User must own and have installed Blade & Sorcery

### Providing Context

**Always provide file locations:**
- ❌ "Modify the spell module"
- ✅ "Modify `Modules/Fireball.cs:25`"

**Always explain why:**
- ❌ "Add this code"
- ✅ "Add this code to register the spell in the tutorial system"

**Always show complete context:**
- ❌ Show only changed lines
- ✅ Show method signature and surrounding code

### Respecting Project Constraints

**Remember:**
- This is a **game mod**, not a standalone application
- Testing requires **VR headset and full game**
- Changes require **game restart** to test
- Build system is **developer-specific** (not CI/CD ready)
- Documentation is **intentionally minimal** (Discord community)
- Architecture is **stable** (30 spells depend on it)

**Don't suggest:**
- Major architectural refactoring (high risk, low benefit)
- Automated testing (not practical for VR)
- Breaking changes to WandModule API (breaks all spells)
- Platform changes (Windows only, Unity only)

**Do suggest:**
- New spell implementations (core use case)
- Improved documentation (helps community)
- Better build portability (helps contributors)
- Utility method additions (helps spell developers)
- Bug fixes to existing spells (safe, valuable)

---

## Quick Reference Card

### Essential File Locations
```
ItemModuleWand.cs:45KB   → Core wand behavior
WandModule.cs:1.3KB      → Spell base class
Modules/Basic.cs:3KB     → Simplest spell example
Utils.cs:82KB            → All utility methods
SequenceTracker.cs:14KB  → Gesture state machine
```

### Spell Creation Checklist
- [ ] Create new file in Modules/
- [ ] Inherit from WandModule
- [ ] Override OnInit(), call base.OnInit()
- [ ] Load EffectData from catalog
- [ ] Define gesture sequence with wand.button.Then()...
- [ ] Implement cast method
- [ ] Call MarkCasted() when spell casts
- [ ] Add null checks for targets
- [ ] Add to Wand.csproj <Compile Include="..."/>
- [ ] Build and test in VR

### Common Code Patterns
```csharp
// Load effect
effectData = Catalog.GetData<EffectData>("Name");

// Gesture sequence
wand.button.Then(() => condition).Do(Cast, "Name");

// Get target
var target = wand.GetTargetEntity(direction, preferLive: true);
if (target == null) return;

// Spawn effect
effect = effectData.Spawn(wand.tip);
effect.SetMainGradient(gradient);
effect.Play();

// Apply force
target.Rigidbody().AddForce(force, ForceMode.VelocityChange);

// Damage creature
if (target.creature is Creature c && !c.isKilled) {
    c.Damage(new CollisionInstance(...));
}

// Haptic feedback
wand.item.Haptic(intensity);

// Mark tutorial
MarkCasted();
```

### Build & Deploy
```bash
# Build
msbuild Wand.sln /p:Configuration=Debug

# Output
bin/Debug/WandModule.dll

# Deploy (manual if post-build fails)
copy WandModule.dll "C:\...\BladeAndSorcery_Data\StreamingAssets\Mods\Wand\"
```

---

## Changelog

**2025-11-19:** Initial creation alongside UPDATES.md
- Comprehensive codebase structure documentation
- Architectural patterns and conventions
- Common tasks and workflows
- Deep dive into key files
- Pitfalls and solutions
- AI assistant guidance

---

**End of CLAUDE.md**

*This document should be updated whenever significant architectural changes occur, new patterns emerge, or common user issues are identified.*
