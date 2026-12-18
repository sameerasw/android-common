# Welcome & Onboarding System

A multi-step, animated onboarding experience designed to guide users through initial setup, preferences, and feature education.

<img width="356" height="792" alt="screen-20260507-162920-1778151549679" src="https://github.com/user-attachments/assets/190e0f3c-b566-4563-8831-1544be1d6234" />

## 1. Onboarding Flow

The system uses an `OnboardingStep` enum to manage the state of the wizard. Transitions between steps are animated using `AnimatedContent` with horizontal slide-and-fade effects.

```kotlin
enum class OnboardingStep {
    WELCOME,
    ORIGIN_CHAT,
    ACKNOWLEDGEMENT,
    PREFERENCES,
    FEATURE_INTRODUCTION,
    WHATS_NEW
}
```

`WelcomeScreen` serves two flows, selected by `isWhatsNewFlow`:

| Flow | Path | Finish |
| :--- | :--- | :--- |
| **First run** | WELCOME → ACKNOWLEDGEMENT → PREFERENCES → FEATURE_INTRODUCTION | `viewModel.setOnboardingCompleted(true, context)` |
| **What's new** (after an update) | WELCOME → ORIGIN_CHAT → WHATS_NEW | `viewModel.completeWhatsNew()` |

### Steps Overview
1.  **Welcome**: App branding, animated logo (receives the [splash handoff](splash.md)) and primary language selection.
2.  **Origin chat** (`OriginChatStep.kt`, what's-new flow only): chat-style animated slide about how the app originated.
3.  **Acknowledgement**: Critical disclaimers regarding system modifications (Shizuku/Root) and crash reporting mode.
4.  **Preferences**: Theme and basic app configuration.
5.  **Feature Introduction**: High-level overview using educational media and [Help/Guides](../components/sheets/help-guide-sheet.md).
6.  **What's new**: Toggle and custom content for the release's new items, see [What's New](whats-new.md).

### Hosting
`MainActivity` shows `WelcomeScreen` in an `AnimatedVisibility` (`fadeIn + slideInVertically`) when `!isOnboardingCompleted || isWhatsNewVisible`. The guided [Tour](tour-anchor.md) stays disabled while this is visible.

## 2. What's New Screen

Shown after an update through the same `WelcomeScreen` (`isWhatsNewFlow = true`). The content comes from `WhatsNewRegistry`, see [What's New](whats-new.md).

### Logo Easter Egg
Using `pointerInput` and `detectDragGestures`, users can manually spin the logo.
- **Haptic Notches**: Small "micro-haptics" are triggered every 2 degrees during rotation.
- **Rick Roll**: If the user spins the logo 10 full rotations (3600°), it triggers an Easter egg that opens a specific YouTube link.

```kotlin
detectDragGestures(
    onDrag = { change, _ ->
        // Calculate rotation based on drag angle
        currentRotation += delta
        if (abs(currentRotation) >= 3600f) triggerEasterEgg()
        HapticUtil.performMicroHaptic(view) // Tactile "texture"
    }
)
```

## 3. State Persistence & Resets

### Completion Flag
Once the user finishes, the flag is saved through `MainViewModel`, which persists it in `SettingsRepository`.
```kotlin
viewModel.setOnboardingCompleted(true, context)
```

### Developer Reset
For debugging or testing, a "Reset onboarding" button is available in [Developer Options](../../logic/utils/developer-mode.md). This clears the completion flag and forces the wizard to appear on the next app launch.

## 4. Best Practices
- **Skip Button**: Always provide a skip button (except on the very first screen) to respect the user's time.
- **Language First**: Always place the [Language Picker](../../logic/utils/languages.md) on the very first screen so the rest of the wizard is readable.
- **Visual Continuity**: Use the same background gradients and rounded corner radius as the main app's card system.
